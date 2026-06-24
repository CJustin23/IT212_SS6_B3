# BÀI 3: Thực hành Refactor & Nâng cấp Giao dịch (Refinement Process)

## 1. Phân tích các lỗ hổng nghiêm trọng của đoạn code ban đầu
Đoạn code thô của lập trình viên tập sự vi phạm nhiều nguyên tắc thiết kế hệ thống quan trọng:
*   **Vi phạm tính Nguyên tử (Atomicity):** Không có `@Transactional`. Nếu `paymentGateway.charge()` thất bại, số lượng tồn kho đã bị trừ trong database sẽ không được hoàn tác (rollback), dẫn đến sai lệch dữ liệu kho.
*   **Lỗi Null Pointer Exception (NPE):** Sử dụng `.orElse(null)` nhưng không kiểm tra null trước khi gọi `product.setStock()`.
*   **Thiếu kiểm tra logic nghiệp vụ:** Không kiểm tra đơn hàng có trống hay không, và quan trọng nhất là không kiểm tra xem số lượng tồn kho có đủ để đáp ứng đơn hàng hay không.
*   **Thiếu Logging & Error Handling:** Khi hệ thống lỗi, không có log để truy vết nguyên nhân. Các ngoại lệ không được định nghĩa rõ ràng để tầng Controller có thể xử lý.

---

## 2. Chi tiết chuỗi Prompt Cải tiến (Refinement Chain)

### Vòng 1: Tập trung vào tính Robustness (Độ bền bỉ)
> **Prompt:** "Hãy cải tiến phương thức `placeOrder` để xử lý các tình huống lỗi. 
> 1. Kiểm tra đầu vào: Đảm bảo `order` và `order.getItems()` không null hoặc rỗng. 
> 2. Kiểm tra tồn kho: Nếu sản phẩm không tồn tại hoặc `stock < quantity`, ném ngoại lệ `OutOfStockException`. 
> 3. Xử lý thanh toán: Nếu `paymentGateway.charge` trả về lỗi hoặc ném exception, hãy bọc lại và ném `PaymentFailedException`."

### Vòng 2: Maintainability & Clean Code (Khả năng bảo trì)
> **Prompt:** "Dựa trên code ở Vòng 1, hãy tối ưu cấu trúc:
> 1. Thêm annotation `@Transactional` (Spring Boot) để đảm bảo rollback toàn bộ nếu có bất kỳ lỗi nào xảy ra (Atomicity).
> 2. Sử dụng thư viện Lombok (`@RequiredArgsConstructor`, `@Getter`) để giảm boilerplate code.
> 3. Tích hợp `@Slf4j` để ghi log INFO khi bắt đầu/kết thúc xử lý và log ERROR kèm stack trace khi có exception."

### Vòng 3: Context-specific Tuning (Hoàn thiện & Kiểm thử)
> **Prompt:** "Đây là bước cuối cùng. Hãy:
> 1. Thay đổi kiểu trả về thành `OrderPlacementResult` (chứa orderId, status, timestamp).
> 2. Viết một class JUnit 5 Test sử dụng Mockito. Test case cần giả lập kịch bản `paymentGateway.charge` ném ngoại lệ và kiểm tra xem hệ thống có ném ra đúng `PaymentFailedException` hay không, đảm bảo các repository không được lưu đơn hàng khi lỗi thanh toán."

---

## 3. Minh chứng chạy thực tế (AI Final Response)

Dưới đây là mã nguồn và test case hoàn chỉnh sau 3 vòng cải tiến:

### OrderPlacementService.java (Optimized)
```java
package com.speedycart.service;

import com.speedycart.exception.*;
import com.speedycart.model.*;
import com.speedycart.repository.*;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.time.LocalDateTime;

@Slf4j
@Service
@RequiredArgsConstructor
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    @Transactional(rollbackFor = Exception.class)
    public OrderPlacementResult placeOrder(Order order) {
        log.info("Starting to place order for customer: {}", order.getCustomerId());

        // 1. Validation
        if (order == null || order.getItems() == null || order.getItems().isEmpty()) {
            throw new IllegalArgumentException("Order or items cannot be null/empty");
        }

        // 2. Inventory Check & Update
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId())
                    .orElseThrow(() -> new ProductNotFoundException("Product not found: " + item.getProductId()));

            if (product.getStock() < item.getQuantity()) {
                log.error("Out of stock: Product {}, Available {}, Requested {}", 
                        product.getId(), product.getStock(), item.getQuantity());
                throw new OutOfStockException("Insufficient stock for product: " + product.getId());
            }

            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
        }

        // 3. Payment Processing
        try {
            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
            log.info("Payment successful for customer: {}", order.getCustomerId());
        } catch (Exception e) {
            log.error("Payment failed for order: {}. Error: {}", order.getId(), e.getMessage());
            throw new PaymentFailedException("Payment gateway error: " + e.getMessage());
        }

        // 4. Save Order
        Order savedOrder = orderRepository.save(order);
        
        return OrderPlacementResult.builder()
                .orderId(savedOrder.getId())
                .status("SUCCESS")
                .timestamp(LocalDateTime.now())
                .build();
    }
}
```

### OrderPlacementServiceTest.java (Mockito)
```java
package com.speedycart.service;

import static org.mockito.Mockito.*;
import static org.junit.jupiter.api.Assertions.*;

import com.speedycart.exception.PaymentFailedException;
import com.speedycart.model.*;
import com.speedycart.repository.*;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;

@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock private InventoryRepository inventoryRepository;
    @Mock private PaymentGateway paymentGateway;
    @Mock private OrderRepository orderRepository;

    @InjectMocks private OrderPlacementService orderPlacementService;

    @Test
    void placeOrder_WhenPaymentFails_ShouldThrowPaymentFailedException() {
        // Given
        Product product = new Product("P1", 10);
        OrderItem item = new OrderItem("P1", 2);
        Order order = new Order("C1", List.of(item), new BigDecimal("100000"));

        when(inventoryRepository.findById("P1")).thenReturn(Optional.of(product));
        doThrow(new RuntimeException("API Error")).when(paymentGateway).charge(anyString(), any());

        // When & Then
        assertThrows(PaymentFailedException.class, () -> orderPlacementService.placeOrder(order));
        
        // Verify: Inventory might be updated in memory but @Transactional will handle DB rollback
        verify(inventoryRepository, times(1)).save(product);
        verify(orderRepository, never()).save(any());
    }
}
```
**Giải thích:** 
- `@Transactional` đảm bảo rằng nếu `paymentGateway.charge` ném lỗi, các thay đổi gọi tới `inventoryRepository.save` sẽ không được commit xuống database.
- JUnit Test sử dụng `verify(..., never())` để khẳng định đơn hàng chưa bao giờ được lưu nếu thanh toán thất bại.

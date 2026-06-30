# Bài 5: Thiết kế Hệ thống Tính điểm Thưởng (Loyalty Points)

## 1. Thiết kế luồng xử lý (Solution Design)

### Input (Dữ liệu đầu vào)
*   `orderAmount` (long): Tổng giá trị đơn hàng (VNĐ).
*   `isWeekend` (boolean): Trạng thái ngày mua hàng (Thứ 7 hoặc Chủ Nhật).
*   `isVIP` (boolean): Hạng thành viên của khách hàng.

### Output (Kết quả trả về)
*   `finalPoints` (double): Tổng số điểm thưởng tích lũy được sau khi áp dụng các quy tắc.

### Sơ đồ xử lý (ASCII Logic Flow)
```text
[Bắt đầu]
    |
    v
[Kiểm tra OrderAmount < 0?] --- (Có) ---> [Ném Exception: IllegalArgumentException]
    |
    v
[Tính điểm cơ bản]
BasePoints = OrderAmount / 100,000
    |
    v
[Kiểm tra Cuối tuần?] --- (Có) ---> [Nhân đôi điểm: BasePoints * 2]
    |                              (Không: Giữ nguyên)
    v
[Tính điểm sau ưu đãi ngày]
    |
    v
[Kiểm tra hạng VIP?] --- (Có) ---> [Cộng thêm 20%: FinalPoints * 1.2]
    |                             (Không: Giữ nguyên)
    v
[Kết thúc: Trả về FinalPoints]
```

---

## 2. Xây dựng Workflow / Mega-Prompt

```markdown
Role: Bạn là một Senior Software Architect chuyên thiết kế hệ thống Loyalty cho sàn thương mại điện tử.
Context: Hệ thống TechShop cần triển khai tính năng tính điểm thưởng cho chiến dịch sale cuối tuần.
Business Rules:
1. Quy tắc cơ bản: 100,000 VNĐ = 1 điểm.
2. Quy tắc thời gian: Mua hàng vào Thứ 7/Chủ Nhật sẽ được x2 tổng điểm.
3. Quy tắc hạng thẻ: Khách hàng VIP được cộng thêm 20% vào số điểm cuối cùng (sau khi đã tính các hệ số nhân khác).

Task:
1. Viết class Java `LoyaltyService` với phương thức `calculatePoints(long orderAmount, boolean isWeekend, boolean isVIP)`.
2. Yêu cầu mã nguồn phải:
   - Xử lý các trường hợp biên (Edge Cases): orderAmount < 0, orderAmount < 100,000.
   - Có Javadoc chuẩn (mô tả business rules, params, return, throws).
   - Code sạch (Clean Code), đặt tên biến rõ ràng.
3. Viết Unit Test (JUnit 5 + Assertions) bao phủ 100% các kịch bản:
   - Đơn hàng thường ngày thường.
   - Đơn hàng cuối tuần.
   - Khách VIP mua ngày thường.
   - Khách VIP mua cuối tuần.
   - Đơn hàng giá trị âm (Exception test).
   - Đơn hàng nhỏ hơn 100,000 VNĐ.

Format: Trả về kết quả trong 2 khối code: 1 cho Logic Code (Java) và 1 cho Unit Test (Java).
```

---

## 3. Kiểm chứng thực tế (Text Log từ AI)

### Khối 1: Logic Code (LoyaltyService.java)

```java
/**
 * Service to handle loyalty point calculations based on TechShop's business rules.
 */
public class LoyaltyService {

    private static final long AMOUNT_PER_POINT = 100_000;
    private static final double VIP_BONUS_RATE = 1.2; // +20%
    private static final int WEEKEND_MULTIPLIER = 2;

    /**
     * Calculates final loyalty points for an order.
     * 
     * @param orderAmount Total amount spent in VNĐ.
     * @param isWeekend   True if the order is placed on Saturday or Sunday.
     * @param isVIP       True if the customer has VIP status.
     * @return Total loyalty points (double).
     * @throws IllegalArgumentException if orderAmount is negative.
     */
    public double calculatePoints(long orderAmount, boolean isWeekend, boolean isVIP) {
        if (orderAmount < 0) {
            throw new IllegalArgumentException("Order amount cannot be negative.");
        }

        // 1. Basic points: 100k = 1 point
        double points = (double) orderAmount / AMOUNT_PER_POINT;

        // 2. Weekend multiplier (x2)
        if (isWeekend) {
            points *= WEEKEND_MULTIPLIER;
        }

        // 3. VIP bonus (+20% after all other multipliers)
        if (isVIP) {
            points *= VIP_BONUS_RATE;
        }

        return points;
    }
}
```

### Khối 2: Unit Test (LoyaltyServiceTest.java)

```java
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class LoyaltyServiceTest {

    private final LoyaltyService loyaltyService = new LoyaltyService();

    @Test
    @DisplayName("Normal customer, Weekday, 500k -> 5 points")
    void testNormalWeekday() {
        assertEquals(5.0, loyaltyService.calculatePoints(500000, false, false));
    }

    @Test
    @DisplayName("Normal customer, Weekend, 500k -> 10 points (x2)")
    void testNormalWeekend() {
        assertEquals(10.0, loyaltyService.calculatePoints(500000, true, false));
    }

    @Test
    @DisplayName("VIP customer, Weekday, 500k -> 6 points (5 + 20%)")
    void testVipWeekday() {
        assertEquals(6.0, loyaltyService.calculatePoints(500000, false, true));
    }

    @Test
    @DisplayName("VIP customer, Weekend, 500k -> 12 points (10 + 20%)")
    void testVipWeekend() {
        assertEquals(12.0, loyaltyService.calculatePoints(500000, true, true));
    }

    @Test
    @DisplayName("Order amount less than 100k -> Fraction point")
    void testSmallOrder() {
        assertEquals(0.5, loyaltyService.calculatePoints(50000, false, false));
    }

    @Test
    @DisplayName("Negative order amount -> Throw Exception")
    void testNegativeAmount() {
        assertThrows(IllegalArgumentException.class, () -> {
            loyaltyService.calculatePoints(-100, false, false);
        });
    }
}
```
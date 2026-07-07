# BÀI TẬP SESSION 02 - BÀI 2: TỐI ƯU PROMPT (BẢO MẬT THÔNG TIN NHẠY CẢM)

**Thông tin sinh viên:**
- **Họ và tên:** Phạm Công Thanh
- **Mã sinh viên:** N24DTCN079
- **Lớp:** Đảm bảo chất lượng phần mềm - PTIT

---

## 1. Nội dung Prompt sau khi tối ưu
```text
Hãy viết lớp `VNPayPaymentService` bằng Java để thực hiện thanh toán trực tuyến qua cổng VNPay.
Yêu cầu ràng buộc nghiêm ngặt về bảo mật:
1. Tuyệt đối không được hardcode bất kỳ API Key, khóa bí mật (Secret Key) hay thông tin nhạy cảm nào trong mã nguồn.
2. Hãy nạp khóa bí mật (HASH_SECRET) từ biến môi trường thông qua hàm `System.getenv("VNPAY_HASH_SECRET")`.
3. Viết thêm logic kiểm tra ở hàm khởi tạo hoặc khi tải cấu hình: Nếu biến môi trường `VNPAY_HASH_SECRET` bị thiếu (null hoặc rỗng), chương trình phải ném ra ngoại lệ `IllegalStateException` kèm thông báo lỗi rõ ràng để đảm bảo hệ thống không chạy trong trạng thái thiếu cấu hình bảo mật.
```

---

## 2. Đoạn mã nguồn Java hoàn chỉnh, an toàn do AI sinh ra

```java
import java.util.Objects;

public class VNPayPaymentService {

    private final String hashSecret;
    private static final String VNP_URL = "https://sandbox.vnpayment.vn/paymentv2/vpcpay.html";

    public VNPayPaymentService() {
        // 1. Nạp khóa bí mật bảo mật từ biến môi trường của hệ thống
        String secretEnv = System.getenv("VNPAY_HASH_SECRET");
        
        // 2. Logic kiểm tra tính toàn vẹn của cấu hình để đảm bảo an toàn vận hành
        if (secretEnv == null || secretEnv.trim().isEmpty()) {
            throw new IllegalStateException("Cấu hình bảo mật lỗi: Thiếu biến môi trường 'VNPAY_HASH_SECRET'. Vui lòng thiết lập biến môi trường trước khi khởi chạy ứng dụng.");
        }
        
        this.hashSecret = secretEnv;
    }

    /**
     * Tạo URL thanh toán VNPay.
     * 
     * @param amount Số tiền thanh toán.
     * @param txnRef Mã tham chiếu giao dịch.
     * @return Chuỗi URL thanh toán VNPay hoàn chỉnh.
     */
    public String createPaymentUrl(double amount, String txnRef) {
        if (amount <= 0) {
            throw new IllegalArgumentException("Số tiền thanh toán phải lớn hơn 0.");
        }
        
        // Mô phỏng logic tạo URL thanh toán.
        // HASH_SECRET (hashSecret) sẽ được sử dụng kết hợp với thuật toán HMAC-SHA512 
        // để tạo chữ ký an toàn vnp_SecureHash cho toàn bộ tham số truyền đi.
        String paymentQuery = "vnp_Amount=" + amount + "&vnp_TxnRef=" + txnRef;
        String secureHash = calculateHMACSHA512(this.hashSecret, paymentQuery);
        
        return VNP_URL + "?" + paymentQuery + "&vnp_SecureHash=" + secureHash;
    }

    /**
     * Hàm giả lập băm dữ liệu bằng HASH_SECRET để tạo chữ ký số.
     */
    private String calculateHMACSHA512(String key, String data) {
        // Trong thực tế, sử dụng Mac.getInstance("HmacSHA512") kết hợp với key để mã hóa dữ liệu.
        return "mock_signature_generated_by_hmac_sha512";
    }
}
```

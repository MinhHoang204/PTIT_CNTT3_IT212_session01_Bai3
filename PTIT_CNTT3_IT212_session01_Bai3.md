**Prompt mới thiết kế:**

Hãy đóng vai trò là một lập trình viên Java đang thực hiện AI Verification. Phân tích đoạn code dưới đây và tập trung kiểm tra các trường hợp biên của nghiệp vụ tính thuế VAT. Đặc biệt, hãy xem xét điều gì xảy ra khi biến amount bằng 0 hoặc là số âm. Nếu phát hiện lỗi logic nghiệp vụ, hãy giải thích ngắn gọn và sửa lại code Java để chỉ cho phép tính VAT khi amount \> 0\. Với giá trị không hợp lệ, hãy chặn xử lý bằng cách ném IllegalArgumentException.

public class TaxCalculator {

    public static double calculateVAT(double amount) {  
        return amount \* 0.1;  
    }

}

**Đoạn code Java đã được AI sửa đổi:** 

public class TaxCalculator {

     public static double calculateVAT(double amount) {

          if (amount \<= 0\) {

                throw new IllegalArgumentException(

                   "Amount must be greater than 0."

               );

           }

           return amount \* 0.1;

       }

} 


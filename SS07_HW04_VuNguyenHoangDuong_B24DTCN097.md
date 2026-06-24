Đáp án: Phương án B
Vì sao phương án B là lựa chọn tối ưu nhất?

Trong kiểm thử phần mềm, một prompt tốt cần cung cấp đầy đủ:

Vai trò (Role)
Mục tiêu (Task)
Công nghệ sử dụng (JUnit 5)
Ràng buộc kỹ thuật
Các trường hợp biên cần bao phủ
Định dạng đầu ra mong muốn

Phương án B đáp ứng đầy đủ các yếu tố trên.

Phân tích chi tiết
1. Xác định rõ vai trò chuyên gia
Hãy đóng vai trò là một chuyên gia kiểm thử phần mềm (Senior QA Engineer)

Điều này giúp AI suy nghĩ theo góc nhìn kiểm thử chuyên nghiệp thay vì chỉ tạo vài test case đơn giản.

2. Chỉ định rõ framework
Sử dụng JUnit 5

AI biết chính xác phải sinh:

@Test
@ParameterizedTest
Assertions.assertTrue()
Assertions.assertFalse()

thay vì nhầm sang:

JUnit 4
TestNG
Spock
Mockito
3. Yêu cầu Parameterized Test
Sử dụng Parameterized Test
(@ParameterizedTest, @ValueSource)

Đây là yêu cầu rất quan trọng vì:

Giảm lặp code
Dễ bảo trì
Kiểm thử nhiều dữ liệu đầu vào

Ví dụ:

@ParameterizedTest
@ValueSource(strings = {
    "Password1@",
    "Admin123#",
    "StrongPass9$"
})
4. Liệt kê đầy đủ Edge Cases

Prompt B yêu cầu rõ:

null
chuỗi rỗng
khoảng trắng
quá ngắn (7 ký tự)
quá dài (21 ký tự)
thiếu chữ hoa
thiếu chữ thường
thiếu số
thiếu ký tự đặc biệt

Đây chính là các trường hợp biên (Boundary Testing) quan trọng nhất của PasswordValidator.

5. Định dạng đầu ra rõ ràng
Trình bày dưới dạng mã nguồn Java JUnit 5 hoàn chỉnh
kèm giải thích tiếng Việt

AI sẽ trả về:

Mã nguồn đầy đủ
Có import
Có class test
Có giải thích

=> Có thể sử dụng ngay.

Loại trừ phương án A

Phương án A:

"Hãy viết unit test cho class PasswordValidator của tôi,
test các trường hợp mật khẩu hợp lệ và không hợp lệ."
Nhược điểm
Quá chung chung

Không yêu cầu:

JUnit 5
Parameterized Test
Edge Cases

AI có thể chỉ sinh:

@Test
void testValidPassword() { }

@Test
void testInvalidPassword() { }

=> Bao phủ kiểm thử rất thấp.

Không nhắc đến Boundary Testing

Có thể bỏ sót:

null
chuỗi rỗng
7 ký tự
21 ký tự

Trong khi đây là các trường hợp quan trọng nhất.

Không chỉ định định dạng

AI có thể:

Trả pseudo code
Trả mô tả
Trả ví dụ không hoàn chỉnh

=> Chất lượng không ổn định.

Loại trừ phương án C

Phương án C:

"Hãy viết lại hàm PasswordValidator sử dụng regex ngắn hơn
để tôi không phải viết unit test."
Sai mục tiêu bài toán

Đề bài yêu cầu:

Viết unit test cho PasswordValidator

Nhưng prompt C lại yêu cầu:

Sửa code

thay vì:

Kiểm thử code
Vi phạm nguyên tắc kiểm thử

Dù code đơn giản hay phức tạp vẫn cần test.

Không có chuyện:

Regex ngắn hơn => không cần test

Ngược lại:

Regex càng phức tạp càng phải test kỹ.

Mã nguồn JUnit 5 Test Class sinh ra từ Prompt B
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.NullAndEmptySource;
import org.junit.jupiter.params.provider.ValueSource;

import static org.junit.jupiter.api.Assertions.*;

class PasswordValidatorTest {

    private final PasswordValidator validator = new PasswordValidator();

    @ParameterizedTest
    @DisplayName("Mật khẩu hợp lệ")
    @ValueSource(strings = {
            "Password1@",
            "Admin123#",
            "StrongPass9$",
            "Welcome2024%"
    })
    void shouldReturnTrueForValidPasswords(String password) {
        assertTrue(validator.isValid(password));
    }

    @ParameterizedTest
    @DisplayName("Null hoặc chuỗi rỗng")
    @NullAndEmptySource
    void shouldReturnFalseForNullOrEmptyPasswords(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest
    @DisplayName("Mật khẩu chứa khoảng trắng")
    @ValueSource(strings = {
            "Password 1@",
            " Admin123#",
            "StrongPass9$ "
    })
    void shouldReturnFalseForPasswordsContainingSpaces(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest
    @DisplayName("Mật khẩu quá ngắn (< 8 ký tự)")
    @ValueSource(strings = {
            "Ab1@abc",
            "A1@bcde"
    })
    void shouldReturnFalseForShortPasswords(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest
    @DisplayName("Mật khẩu quá dài (> 20 ký tự)")
    @ValueSource(strings = {
            "Password1234567890@AB",
            "VeryLongPassword123#XYZ"
    })
    void shouldReturnFalseForLongPasswords(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest
    @DisplayName("Thiếu chữ hoa")
    @ValueSource(strings = {
            "password1@",
            "admin123#"
    })
    void shouldReturnFalseWhenMissingUppercase(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest
    @DisplayName("Thiếu chữ thường")
    @ValueSource(strings = {
            "PASSWORD1@",
            "ADMIN123#"
    })
    void shouldReturnFalseWhenMissingLowercase(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest
    @DisplayName("Thiếu chữ số")
    @ValueSource(strings = {
            "Password@",
            "Admin#Test"
    })
    void shouldReturnFalseWhenMissingDigit(String password) {
        assertFalse(validator.isValid(password));
    }

    @ParameterizedTest
    @DisplayName("Thiếu ký tự đặc biệt")
    @ValueSource(strings = {
            "Password123",
            "Admin2024"
    })
    void shouldReturnFalseWhenMissingSpecialCharacter(String password) {
        assertFalse(validator.isValid(password));
    }
}
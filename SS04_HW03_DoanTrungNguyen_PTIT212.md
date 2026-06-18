## **Phân tích lý do prompt thô dễ bỏ sót lỗi**

Prompt:

"Mã này bị lỗi gì?"

là một prompt quá chung chung nên AI rất dễ bỏ sót lỗi logic.

### **Thiếu Role (Vai trò)**

* Không yêu cầu AI đóng vai Code Auditor hoặc QA Engineer.  
* AI thường chỉ kiểm tra:  
  * lỗi cú pháp  
  * lỗi biên dịch  
  * cảnh báo phổ biến

Trong khi đoạn code này:

* Biên dịch thành công.  
* Không có lỗi syntax.  
* Không có warning đáng chú ý.

### **Thiếu Goal (Mục tiêu)**

Prompt không yêu cầu:

* Phân tích hành vi thực tế của chương trình.  
* Chạy thử bằng dữ liệu đầu vào cụ thể.  
* Tìm lỗi logic.

Do đó AI có thể kết luận:

"Code chạy được bình thường."

mà không phát hiện lỗi.

### **Thiếu Context (Ngữ cảnh)**

Không có testcase minh họa.

Ví dụ:

int\[\] arr \= {1, 2, 3, 4};

Người đọc mới thấy rõ vấn đề:

i \= 0

j \= 0

arr\[0\] \== arr\[0\]

luôn đúng.

Kết quả:

return 1;

Mặc dù mảng không hề có phần tử trùng lặp.

### **Thiếu Constraint (Ràng buộc)**

Prompt không yêu cầu:

* Tìm lỗi logic biên.  
* Đánh giá độ phức tạp thuật toán.  
* Đề xuất thuật toán tốt hơn.

AI có thể bỏ qua cả lỗi logic lẫn vấn đề hiệu năng.

### **Thiếu Format (Định dạng)**

Không yêu cầu:

* Phân tích nguyên nhân.  
* Minh họa bằng testcase.  
* Sinh code đã sửa.

\=\> Kết quả dễ mang tính nhận xét chung chung.

## **Prompt tối ưu mới**

Hãy đóng vai một Code Auditor chuyên đánh giá chất lượng mã nguồn Java và phát hiện lỗi logic tiềm ẩn.

Nhiệm vụ:

1. Phân tích đoạn mã Java bên dưới.  
2. Mô phỏng quá trình chạy bằng testcase:  
   int\[\] arr \= {1, 2, 3, 4};  
3. Xác định chính xác lỗi logic khiến chương trình trả về kết quả sai.  
4. Giải thích nguyên nhân gốc rễ của lỗi.  
5. Đánh giá độ phức tạp thuật toán hiện tại.  
6. Đề xuất giải pháp tối ưu hơn sử dụng HashSet.  
7. Sinh lại mã nguồn Java hoàn chỉnh.

Bối cảnh:

Hàm được thiết kế để tìm phần tử xuất hiện lặp lại đầu tiên trong mảng số nguyên.

Ràng buộc:

* Phải chứng minh lỗi bằng testcase đã cho.  
* Phải giải thích vì sao arr\[i\] tự so sánh với chính nó.  
* Phải thay thuật toán O(N²) bằng HashSet O(N).  
* Giữ nguyên chức năng trả về phần tử trùng lặp đầu tiên tìm thấy.  
* Nếu không có phần tử trùng lặp thì trả về null.

Định dạng đầu ra:

1. Phân tích lỗi.  
2. Minh họa testcase.  
3. So sánh độ phức tạp cũ và mới.  
4. Mã nguồn Java hoàn chỉnh.

Mã nguồn cần phân tích:

public class DuplicateFinder {

public static Integer findDuplicate(int\[\] arr) {

    for (int i \= 0; i \< arr.length; i++) {

        for (int j \= i; j \< arr.length; j++) {

            if (arr\[i\] \== arr\[j\]) {

                return arr\[i\];

            }

        }

    }

    return null;

}

}

**Mã nguồn Java đã sửa bằng HashSet**

import java.util.HashSet;

import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int\[\] arr) {

        if (arr \== null || arr.length \== 0\) {

            return null;

        }

        Set\<Integer\> visited \= new HashSet\<\>();

        for (int num : arr) {

            if (visited.contains(num)) {

                return num;

            }

            visited.add(num);

        }

        return null;

    }

    public static void main(String\[\] args) {

        int\[\] arr1 \= {1, 2, 3, 4};

        System.out.println(findDuplicate(arr1)); // null

        int\[\] arr2 \= {1, 2, 3, 2, 5};

        System.out.println(findDuplicate(arr2)); // 2

        int\[\] arr3 \= {7, 8, 9, 7};

        System.out.println(findDuplicate(arr3)); // 7

    }

}

### **So sánh độ phức tạp**

**Thuật toán cũ**

Hai vòng lặp lồng nhau

\=\> O(N²)

**Thuật toán mới**

Duyệt mảng một lần

HashSet tra cứu trung bình O(1)

\=\> O(N)

Kết quả:

* Phát hiện đúng phần tử trùng lặp.  
* Không còn lỗi tự so sánh `arr[i] == arr[i]`.  
* Hiệu năng cải thiện từ **O(N²)** xuống **O(N)**.


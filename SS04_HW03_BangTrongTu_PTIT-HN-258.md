### 1. PHÂN TÍCH: Tại sao prompt thô dễ bỏ sót lỗi logic?

**Lý do chính:**

1. **Thiếu context kiểm thử cụ thể:** Prompt chung chung "Mã này bị lỗi gì?" không cung cấp test case, nên AI chỉ phân tích code bề ngoài mà không verify hành vi thực tế.

2. **Cú pháp hoàn toàn đúng:** Mã không có lỗi compile, không có warning, nên AI dễ kết luận code "chính xác" nếu chỉ scan syntax.

3. **Logic sai tinh tế:** Lỗi nằm ở `j = i` thay vì `j = i + 1`. Phần tử tự so sánh với chính nó (`arr[i] == arr[i]` luôn true), khiến hàm luôn trả về `arr[0]` lần đầu tiên. AI có thể bỏ sót nếu không trace code step-by-step.

4. **Vô tình đúng với một số input:** Nếu mảng thực sự chứa phần tử trùng lặp, hàm vẫn trả về kết quả đúng (mặc dù vì lý do sai). AI có thể nhầm lẫn.

5. **Không yêu cầu optimization:** Prompt thô không nêu rõ yêu cầu cải thiện hiệu năng, nên AI không có lý do để xem xét lại logic.

---

### 2. PROMPT TỐI ƯU THIẾT KẾ MỚI

```
[Code Auditor Mode]

Bạn là một Code Auditor chuyên phát hiện lỗi logic tinh tế trong code Java.

Mã nguồn dưới đây dự định tìm phần tử TRÙNG LẶP ĐẦU TIÊN trong mảng số nguyên:

```java
public class DuplicateFinder {
    public static Integer findDuplicate(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            for (int j = i; j < arr.length; j++) {
                if (arr[i] == arr[j]) {
                    return arr[i];
                }
            }
        }
        return null;
    }
}
```

**Test case để phát hiện lỗi:**
- Input: `int[] arr = {1, 2, 3, 4}` (không có phần tử trùng lặp)
- Output hiện tại: `1` (SAI - không tồn tại phần tử trùng)
- Output mong đợi: `null`

**Yêu cầu:**
1. Chỉ rõ lỗi logic và giải thích tại sao code lại luôn trả về arr[0]
2. Viết lại hàm sử dụng HashSet để:
   - Khắc phục lỗi logic
   - Giảm độ phức tạp từ O(N²) xuống O(N)
   - Tăng hiệu năng xử lý mảng lớn
3. Cung cấp code đã sửa và test case để verify
```

---

### 3. MÃ NGUỒN JAVA ĐÃ SỬA - SỬ DỤNG HASHSET

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {
    
    /**
     * Tìm phần tử TRÙNG LẶP ĐẦU TIÊN trong mảng
     * 
     * Độ phức tạp: O(N) - thay vì O(N²) ở phiên bản cũ
     * Không gian bổ sung: O(N) - HashSet lưu các phần tử đã duyệt
     * 
     * @param arr mảng số nguyên cần kiểm tra
     * @return phần tử trùng lặp đầu tiên, hoặc null nếu không có
     */
    public static Integer findDuplicate(int[] arr) {
        if (arr == null || arr.length == 0) {
            return null;
        }
        
        Set<Integer> seen = new HashSet<>();
        
        for (int num : arr) {
            if (seen.contains(num)) {
                // Tìm thấy phần tử trùng lặp
                return num;
            }
            seen.add(num);
        }
        
        // Không có phần tử trùng lặp
        return null;
    }
    
    // Test cases
    public static void main(String[] args) {
        // Test 1: Mảng không có trùng lặp
        int[] test1 = {1, 2, 3, 4};
        System.out.println("Test 1 - Không có trùng: " + findDuplicate(test1)); // Expected: null
        
        // Test 2: Mảng có một phần tử trùng
        int[] test2 = {1, 2, 3, 2, 4};
        System.out.println("Test 2 - Có trùng (2): " + findDuplicate(test2)); // Expected: 2
        
        // Test 3: Mảng có trùng lặp từ đầu
        int[] test3 = {5, 5, 1, 2, 3};
        System.out.println("Test 3 - Trùng từ đầu (5): " + findDuplicate(test3)); // Expected: 5
        
        // Test 4: Mảng rỗng
        int[] test4 = {};
        System.out.println("Test 4 - Rỗng: " + findDuplicate(test4)); // Expected: null
        
        // Test 5: Mảng chỉ có 1 phần tử
        int[] test5 = {42};
        System.out.println("Test 5 - Một phần tử: " + findDuplicate(test5)); // Expected: null
    }
}
```
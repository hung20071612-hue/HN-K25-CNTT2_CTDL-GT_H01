# BÀI LÀM PHA 2 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:*Nguyễn Tuấn Hưng*
- **Lớp:*CNTT2*
- **Link repository:*https://github.com/hung20071612-hue/HN-K25-CNTT2_CTDL-GT_H01.git*
- **Công cụ AI đã dùng (ChatGPT/Claude/Gemini):*Gemini*
- **Link trò chuyện (Share), mỗi cuộc trò chuyện một dòng:*https://share.gemini.google/pGdOuxY3568A*

## 4.6. Đơn giặt rời hàng chờ

> Chấm trực tiếp trên file cleanpro/hang_doi.py (phương thức roi_hang).

- [X] roi_hang

## 4.7. Kiểm thử roi_hang với pytest

> Hai hàm test chấm trực tiếp trên file cleanpro/test_roi_hang.py.

### Kết quả chạy python -m pytest -q test_roi_hang.py

..                                                                                                               [100%]
================================================== warnings summary ===================================================
..\..\..\AppData\Local\Programs\Python\Python314\Lib\site-packages\anyio\pytest_plugin.py:14
  C:\Users\Admin\AppData\Local\Programs\Python\Python314\Lib\site-packages\anyio\pytest_plugin.py:14: PytestRemovedIn10Warning: _pytest.python.CallSpec2 has been renamed to CallSpec.
  The CallSpec2 alias will be removed in pytest 10.
  Update imports to use CallSpec instead.
  See https://docs.pytest.org/en/stable/deprecations.html#callspec2-renamed
    from _pytest.python import CallSpec2

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
2 passed, 1 warning in 0.02s

## 4.8. Kiểm chứng và phân tích

### a) Kết quả chạy python kiem_chung.py

TH1. Hàng rỗng, gọi roi_hang("DG-111")
   roi_hang trả False; to_list() = []; size() = 0; head is None: True; tail is None: True
TH2. Hàng chỉ có DG-111, đơn giặt đó rời hàng
   roi_hang trả True; to_list() = []; size() = 0; head is None: True; tail is None: True
TH3. Hàng DG-111, DG-222, DG-333; đơn giặt cuối rời hàng, sau đó thêm DG-444
   roi_hang trả True; to_list() = ['DG-111', 'DG-222']; size() = 2; head is None: False; tail is None: False
   Sau khi thêm DG-444: to_list() = ['DG-111', 'DG-222', 'DG-444']; size() = 3; head is None: False; tail is None: False
TH4. Hàng DG-111, DG-222; gọi roi_hang("DG-999") (không có trong hàng)
   roi_hang trả False; to_list() = ['DG-111', 'DG-222']; size() = 2; head is None: False; tail is None: False

| Trường hợp | Đúng/Sai so với Mục 4.6 | Nếu Sai: chỗ sai |
|---|---|---|
| TH1. Hàng rỗng | Đúng| |
| TH2. Hàng chỉ có 1 đơn giặt, đơn giặt đó rời hàng | Đúng| |
| TH3. Đơn giặt cuối rời hàng, sau đó thêm 1 đơn giặt mới | Đúng| |
| TH4. Mã đơn giặt không có trong hàng | Đúng| |

### b) Độ phức tạp của roi_hang

| Bước | Độ phức tạp (xấu nhất) | Lý do (một câu) |
|---|---|---|
| Tìm node có giá trị value | O(n)| |
| Gỡ node khỏi hàng (đã biết node đó và node đứng trước) | O(1)| |

Đổi sang danh sách liên kết đôi, độ phức tạp của cả roi_hang có giảm không? Vì sao?

Không giảm, độ phức tạp tổng thể vẫn là O(n) vì dù gỡ node đã biết mất O(1), chương trình vẫn phải duyệt tuyến tính từ đầu danh sách để tìm node có giá trị value

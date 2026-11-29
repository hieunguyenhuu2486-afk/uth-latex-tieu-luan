# Mẫu LaTeX tiểu luận UTH (bản cá nhân hóa)

Mẫu báo cáo tiếng Việt dùng trên Overleaf, biên dịch bằng **XeLaTeX**, phông Times New Roman.
Đây không phải mẫu chính thức của trường. Hãy đối chiếu với yêu cầu của giảng viên.

## Cách dùng

1. Trên GitHub bấm **Code → Download ZIP**, vào Overleaf chọn **New project → Upload project**.
2. Trong phần cài đặt trình biên dịch: **Main document** là `main.tex`, **Compiler** là **XeLaTeX**.
3. Bấm **Recompile**.

## Sửa ở đâu

| Việc | File |
|---|---|
| Thông tin bìa, bật/tắt các trang | `thongtin.tex` |
| Bảng phân công | `frontmatter/phancong.tex` |
| Lời cam đoan, lời cảm ơn | `frontmatter/camdoan_camon.tex` |
| Nội dung bài | `chapters/` (thêm file mới thì thêm dòng `\input` trong `main.tex`) |
| Kết luận, khai báo AI | `chapters/ketluan.tex`, `chapters/khaibao_ai.tex` |
| Tài liệu tham khảo | `refs.bib` |
| Ảnh | thư mục `figures/` (tên không dấu, không khoảng trắng) |

`preamble.tex` là quy định hình thức, bình thường không cần sửa.

## Quy tắc viết

- Tiêu đề: `\tieudelon{...}` (cấp 1), `\section{...}` (cấp 2), `\subsection{...}` (cấp 3). Không dùng cấp 4.
- Bảng: `\caption` đặt **trên**; hình: `\caption` đặt **dưới**.
- Đặt `\label` ngay sau `\caption`; sau đó ghi nguồn bằng `\source{...}`.
- Trích dẫn bằng `\cite{...}`, không gõ tay số `[1]`.
- Tác giả tiếng Việt và tên cơ quan trong `refs.bib` đặt trong `{{...}}`.

## Ghi nhận

Phát triển từ [vanphat111/uth_latex_template_vi](https://github.com/vanphat111/uth_latex_template_vi),
giấy phép MIT (xem file `LICENSE`, giữ nguyên dòng ghi tên tác giả gốc).
Logo thuộc về Trường Đại học Giao thông vận tải TP. Hồ Chí Minh; giấy phép MIT của mã nguồn không bao gồm quyền đối với logo.

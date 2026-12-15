# Bán nước 2000 (bản Vercel)

Ứng dụng ghi bán hàng dùng chung cho 3 người, không mã PIN.
Dữ liệu nằm ở sổ chung Supabase hiện tại (cùng sổ với bản Lovable), nên hai bản thấy cùng số liệu.
Ghi khi mất mạng: dòng bán được giữ trong máy, có mạng tự đồng bộ đúng một lần.

Deploy: Import kho này vào Vercel rồi bấm Deploy. Không cần cài đặt gì thêm.

Lưu ý: sổ chung vẫn nằm ở backend Supabase của bản Lovable. Nếu sau này bỏ hẳn Lovable/backend đó thì bản này cũng mất sổ chung, cần chuyển sổ sang nơi khác trước.

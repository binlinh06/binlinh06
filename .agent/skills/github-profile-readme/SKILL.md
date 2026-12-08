---
name: github-profile-readme
description: Thiết kế và refactor GitHub Profile README, custom SVG trong assets/ và GitHub Actions workflows theo phong cách hiện đại, tương thích tuyệt đối với GitHub Markdown.
---

# Quy tắc thiết kế GitHub Profile
1. **Tương thích GitHub Sanitizer:** Không dùng `<script>`, `<iframe>`, hoặc inline CSS phức tạp trong `README.md`. Mọi hiệu ứng chuyển động (animation), gradient, layout phức tạp phải viết trong file `.svg` đặt ở `assets/`.
2. **Hỗ trợ Dark/Light Mode:** Sử dụng thẻ `<picture>` kết hợp `prefers-color-scheme` hoặc hậu tố `#gh-dark-mode-only` / `#gh-light-mode-only` để giao diện đẹp trên cả hai chế độ sáng/tối.
3. **Bố cục & Thẩm mỹ:** Tránh bố cục rập khuôn (chỉ xếp chồng các badge shields.io). Ưu tiên thiết kế Bento Grid hoặc thẻ SVG đồng bộ về bảng màu (tối đa 1 màu chủ đạo + 1 màu nhấn) và font chữ.
4. **GitHub Actions:** Khi sửa `.github/workflows/`, đảm bảo quyền `permissions: contents: write` hợp lệ và dùng phiên bản action mới nhất (như `actions/checkout@v4`).
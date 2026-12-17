# Gia Hoàng – Website Giới Thiệu Sản Phẩm Bảo Hộ Lao Động

**Ngôn ngữ / Languages:** [Tiếng Việt](#vietnamese) | [English](#english)

<a id="vietnamese"></a>

Website giới thiệu doanh nghiệp và danh mục sản phẩm cho **Công ty TNHH SX TM Bảo hộ lao động Gia Hoàng**, xây dựng bằng **Blazor WebAssembly Standalone (.NET 10)** theo kiến trúc tĩnh, tối ưu hiệu năng và sẵn sàng triển khai lên **Cloudflare Pages**.

---

## Tổng quan tính năng

- **Landing Page (`/`)**:
  - **Hero Section**: Giới thiệu thương hiệu Gia Hoàng, CTA điều hướng danh mục và gọi nhanh hotline `0901290023`, hiển thị trực quan sản phẩm thực tế và số liệu catalog từ JSON.
  - **Giới thiệu doanh nghiệp**: Trình bày lĩnh vực sản xuất và phân phối quần áo bảo hộ lao động, đồng phục doanh nghiệp và thiết bị bảo vệ cá nhân (PPE).
  - **Danh mục sản phẩm**: Tự động tổng hợp **18 nhóm sản phẩm** từ dữ liệu JSON, hỗ trợ mở rộng xem toàn bộ danh mục và điều hướng lọc nhanh.
  - **Sản phẩm tiêu biểu**: Hiển thị 8 sản phẩm đại diện đa dạng danh mục ngay trên trang chủ.
  - **Liên hệ**: Thông tin doanh nghiệp, hotline `0901290023` và biểu mẫu gửi nhu cầu tư vấn.
- **Trang danh sách sản phẩm (`/san-pham`)**:
  - Tải toàn bộ **219 sản phẩm** từ `wwwroot/data/normalized_products.json` và cache trong phiên làm việc.
  - Tìm kiếm theo tên sản phẩm hoặc tên danh mục.
  - Lọc theo danh mục qua dropdown hoặc thanh chip, đồng bộ query string (`?category=...&q=...`).
  - Phân trang (16 sản phẩm/trang) giúp DOM gọn nhẹ và phản hồi nhanh.
  - Đầy đủ trạng thái tải dữ liệu (loading), lỗi kèm nút thử lại, và không tìm thấy kết quả.
- **Trang chi tiết sản phẩm (`/san-pham/{Id}`)**:
  - Hiển thị hình ảnh sản phẩm (kèm ảnh dự phòng `placeholder-product.svg` khi có lỗi tải).
  - Tự động lọc và chỉ hiển thị các thông số kỹ thuật đã xác nhận (ẩn các trường trống hoặc giá trị `"Đang cập nhật"`).
  - Hiển thị tối đa 4 sản phẩm liên quan cùng danh mục và nút gọi tư vấn trực tiếp.

---

## Công nghệ sử dụng

| Thành phần | Chi tiết |
| --- | --- |
| Framework | .NET 10 – Blazor WebAssembly Standalone (`Microsoft.AspNetCore.Components.WebAssembly` 10.0.12) |
| Giao diện | Razor Components, HTML5, CSS3 (CSS Design Tokens), Bootstrap 5 |
| Ngôn ngữ | C# |
| Dữ liệu | JSON tĩnh (`wwwroot/data/normalized_products.json`) |
| Kiểu chữ | `Be Vietnam Pro` (Google Fonts) |
| Mục tiêu triển khai | Cloudflare Pages (Static Hosting) |

---

## Cấu trúc thư mục

```text
PPE.LandingPage/
├── Components/
│   ├── Layout/
│   │   ├── SiteHeader.razor          # Header dính đầu trang, topbar hotline, menu desktop/mobile
│   │   └── SiteFooter.razor          # Footer thông tin Gia Hoàng & điều hướng
│   ├── Sections/
│   │   ├── HeroSection.razor         # Hero giới thiệu & showcase sản phẩm
│   │   ├── AboutSection.razor        # Giới thiệu năng lực & lĩnh vực hoạt động
│   │   ├── CategorySection.razor     # Lưới danh mục sản phẩm từ JSON
│   │   ├── FeaturedProductsSection.razor # Sản phẩm tiêu biểu trên trang chủ
│   │   └── ContactSection.razor      # Thông tin hotline & biểu mẫu liên hệ
│   └── Shared/
│       └── ProductCard.razor         # Card sản phẩm dùng chung (lazy loading ảnh)
├── Layout/
│   └── MainLayout.razor              # Layout chính dùng SiteHeader và SiteFooter
├── Models/
│   └── ProductModels.cs              # Model dữ liệu JSON, chuẩn hóa đường dẫn ảnh, BrandInfo
├── Pages/
│   ├── Home.razor                    # Trang chủ (/)
│   ├── Products.razor                # Danh sách sản phẩm (/san-pham)
│   ├── ProductDetail.razor           # Chi tiết sản phẩm (/san-pham/{Id})
│   └── NotFound.razor                # Trang 404 (/not-found)
├── Services/
│   └── ProductCatalogService.cs      # Đọc, cache, lọc và phân nhóm dữ liệu JSON
├── wwwroot/
│   ├── css/app.css                   # Hệ thống CSS variables & style responsive
│   ├── data/normalized_products.json # Dữ liệu chính thức 219 sản phẩm
│   ├── images/                       # Hình ảnh sản phẩm và placeholder-product.svg
│   └── index.html                    # Shell HTML, SEO meta tags & boot loader
├── Program.cs                        # Đăng ký DI & khởi tạo WebAssemblyHost
└── PPE.LandingPage.csproj            # Cấu hình dự án .NET 10
```

---

## Yêu cầu hệ thống

- [.NET 10 SDK](https://dotnet.microsoft.com/download) trở lên.

---

## Hướng dẫn chạy cục bộ (Local Development)

1. Di chuyển vào thư mục dự án:

```bash
cd PPE.LandingPage
```

2. Khôi phục gói phụ thuộc và biên dịch:

```bash
dotnet restore
dotnet build
```

3. Chạy máy chủ phát triển:

```bash
dotnet run --urls http://localhost:5013
```

4. Mở trình duyệt tại:
   - Trang chủ: `http://localhost:5013/`
   - Danh sách sản phẩm: `http://localhost:5013/san-pham`
   - Chi tiết sản phẩm: `http://localhost:5013/san-pham/product-0001`

---

## Build & Triển khai lên Cloudflare Pages

Dự án không sử dụng backend hay cơ sở dữ liệu, toàn bộ đầu ra là các tệp tĩnh sẵn sàng cho Cloudflare Pages.

### Build bản phát hành (Release)

```bash
dotnet publish PPE.LandingPage.csproj -c Release -o dist
```

Thư mục tài nguyên tĩnh sau khi publish nằm tại `dist/wwwroot`.

### Cấu hình trên Cloudflare Pages

- **Build command**: `dotnet publish PPE.LandingPage.csproj -c Release -o dist`
- **Build output directory**: `dist/wwwroot`

> **Lưu ý về định tuyến SPA**: Với các đường dẫn con như `/san-pham` hoặc `/san-pham/product-0001`, Cloudflare Pages tự động phục vụ fallback về `index.html` nếu không có tệp `404.html` riêng (hoặc có thể sao chép `index.html` thành `404.html` trong bước build nếu cần hỗ trợ điều hướng trực tiếp từ URL).

---

## Quy ước dữ liệu & bảo trì

- Toàn bộ dữ liệu sản phẩm và thông số kỹ thuật được đọc từ `wwwroot/data/normalized_products.json`. Không hardcode sản phẩm, giá bán hoặc chứng nhận chưa có trong dữ liệu gốc.
- Đường dẫn ảnh dạng `../images/...` trong JSON được tự động chuẩn hóa về `images/...` qua `ProductItem.NormalizeImagePath` để hoạt động ổn định từ root khi triển khai.
- Thông tin thương hiệu và hotline tập trung tại `BrandInfo` trong `Models/ProductModels.cs` (`0901290023`).
- Màu sắc, khoảng cách, bo góc và bóng đổ được quản lý tập trung bằng CSS variables (`--gh-*`) trong `wwwroot/css/app.css`.

<a id="english"></a>

# Gia Hoàng – Personal Protective Equipment Landing Page

A company and product catalog website for **Gia Hoàng Labor Protection Manufacturing and Trading Company Limited**, built with **Blazor WebAssembly Standalone (.NET 10)** as a static site, optimized for performance and ready to deploy to **Cloudflare Pages**.

---

## Features

- **Landing page (`/`)**:
  - **Hero section**: Introduces the Gia Hoàng brand, provides catalog navigation and a quick-call hotline (`0901290023`), and showcases product imagery and catalog statistics from JSON.
  - **Company introduction**: Presents the company's manufacturing and distribution of workwear, corporate uniforms, and personal protective equipment (PPE).
  - **Product categories**: Automatically displays **18 product categories** from JSON, with options to browse the full catalog and quickly filter products.
  - **Featured products**: Shows 8 products from a range of categories on the home page.
  - **Contact**: Company information, hotline (`0901290023`), and an inquiry form.
- **Product listing (`/san-pham`)**:
  - Loads all **219 products** from `wwwroot/data/normalized_products.json` and caches them for the current session.
  - Search by product or category name.
  - Filter by category using a dropdown or chips, with filters synchronized to the query string (`?category=...&q=...`).
  - Pagination (16 products per page) keeps the DOM compact and responsive.
  - Includes loading, error with retry, and no-results states.
- **Product details (`/san-pham/{Id}`)**:
  - Displays product images, with `placeholder-product.svg` as a fallback if an image fails to load.
  - Shows only confirmed technical specifications; empty fields and values marked `"Đang cập nhật"` are hidden.
  - Displays up to 4 related products from the same category and a button to call for assistance.

---

## Technologies

| Component | Details |
| --- | --- |
| Framework | .NET 10 – Blazor WebAssembly Standalone (`Microsoft.AspNetCore.Components.WebAssembly` 10.0.12) |
| UI | Razor Components, HTML5, CSS3 (CSS design tokens), Bootstrap 5 |
| Language | C# |
| Data | Static JSON (`wwwroot/data/normalized_products.json`) |
| Typeface | `Be Vietnam Pro` (Google Fonts) |
| Deployment target | Cloudflare Pages (static hosting) |

---

## Project structure

```text
PPE.LandingPage/
├── Components/
│   ├── Layout/
│   │   ├── SiteHeader.razor          # Sticky header, hotline top bar, desktop/mobile navigation
│   │   └── SiteFooter.razor          # Gia Hoàng company information and navigation
│   ├── Sections/
│   │   ├── HeroSection.razor         # Introductory hero and product showcase
│   │   ├── AboutSection.razor        # Company capabilities and business areas
│   │   ├── CategorySection.razor     # Product category grid generated from JSON
│   │   ├── FeaturedProductsSection.razor # Featured products on the home page
│   │   └── ContactSection.razor      # Hotline information and contact form
│   └── Shared/
│       └── ProductCard.razor         # Reusable product card with lazy-loaded images
├── Layout/
│   └── MainLayout.razor              # Main layout with SiteHeader and SiteFooter
├── Models/
│   └── ProductModels.cs              # JSON models, image path normalization, BrandInfo
├── Pages/
│   ├── Home.razor                    # Home page (/)
│   ├── Products.razor                # Product listing (/san-pham)
│   ├── ProductDetail.razor           # Product details (/san-pham/{Id})
│   └── NotFound.razor                # 404 page (/not-found)
├── Services/
│   └── ProductCatalogService.cs      # Reads, caches, filters, and groups JSON catalog data
├── wwwroot/
│   ├── css/app.css                   # CSS variables and responsive styles
│   ├── data/normalized_products.json # Official data for 219 products
│   ├── images/                       # Product images and placeholder-product.svg
│   └── index.html                    # HTML shell, SEO meta tags, and boot loader
├── Program.cs                        # Dependency injection and WebAssemblyHost startup
└── PPE.LandingPage.csproj            # .NET 10 project configuration
```

---

## Requirements

- [.NET 10 SDK](https://dotnet.microsoft.com/download) or later.

---

## Local development

1. Change to the project directory:

```bash
cd PPE.LandingPage
```

2. Restore dependencies and build:

```bash
dotnet restore
dotnet build
```

3. Start the development server:

```bash
dotnet run --urls http://localhost:5013
```

4. Open the following URLs in your browser:
   - Home: `http://localhost:5013/`
   - Product listing: `http://localhost:5013/san-pham`
   - Product details: `http://localhost:5013/san-pham/product-0001`

---

## Build and deploy to Cloudflare Pages

The project has no backend or database. Its output consists entirely of static files ready for Cloudflare Pages.

### Build a release

```bash
dotnet publish PPE.LandingPage.csproj -c Release -o dist
```

The published static assets are located in `dist/wwwroot`.

### Cloudflare Pages configuration

- **Build command**: `dotnet publish PPE.LandingPage.csproj -c Release -o dist`
- **Build output directory**: `dist/wwwroot`

> **SPA routing note**: For nested paths such as `/san-pham` or `/san-pham/product-0001`, Cloudflare Pages serves `index.html` as a fallback when no separate `404.html` file exists. If direct navigation to nested URLs requires it, `index.html` can also be copied to `404.html` during the build.

---

## Data conventions and maintenance

- Product data and specifications are read from `wwwroot/data/normalized_products.json`. Do not hardcode products, prices, or certifications that are not present in the source data.
- Image paths such as `../images/...` in JSON are normalized to `images/...` by `ProductItem.NormalizeImagePath` so they work from the deployment root.
- Brand and hotline information are centralized in `BrandInfo` in `Models/ProductModels.cs` (`0901290023`).
- Colors, spacing, border radii, and shadows are managed through CSS variables (`--gh-*`) in `wwwroot/css/app.css`.

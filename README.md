<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>CÔNG TY TNHH VẬN TẢI DU LỊCH HOÀNG LÂN | Thuê Xe Tự Lái & Du Lịch Đà Nẵng - hoanglan.com</title>
  <meta name="description" content="CÔNG TY TNHH VẬN TẢI DU LỊCH HOÀNG LÂN - Dịch vụ thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, thuê xe có tài xế 4-29 chỗ, Limousine, đưa đón sân bay Đà Nẵng. Hotline: 0905.662.432." />

  <!-- Meta Thumbnail khi chia sẻ link trang web (sử dụng trực tiếp ảnh Logo Hoàng Lân) -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="hoanglan.com - Vận Tải Du Lịch Hoàng Lân" />
  <meta property="og:title" content="CÔNG TY TNHH VẬN TẢI DU LỊCH HOÀNG LÂN | Thuê Xe Đà Nẵng" />
  <meta property="og:description" content="Thuê xe tự lái 4-5-7 chỗ, xe điện VinFast, xe có tài xế 4-29 chỗ & Limousine tại Hòa Tiến, Đà Nẵng. Hotline: 0905.662.432." />
  <meta property="og:url" content="https://hoanglan.com" />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1t2hdWGH4CXohwIKw8HmEIFJyz_5WvCG1&sz=w1000" />
  <meta property="og:image:width" content="1000" />
  <meta property="og:image:height" content="1000" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="CÔNG TY TNHH VẬN TẢI DU LỊCH HOÀNG LÂN - hoanglan.com" />
  <meta name="twitter:description" content="Thuê xe tự lái, xe điện VinFast, xe có tài xế & tour du lịch Đà Nẵng uy tín. Hotline: 0905.662.432." />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1t2hdWGH4CXohwIKw8HmEIFJyz_5WvCG1&sz=w1000" />
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1t2hdWGH4CXohwIKw8HmEIFJyz_5WvCG1&sz=w256" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Font chữ chuẩn Flatsome (Inter / Roboto gọn gàng, sắc nét) -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <style>
    /* ==========================================================================
       BẢNG MÀU THƯƠNG HIỆU HOÀNG LÂN (ĐỒNG BỘ MÀU LOGO: XANH NAVY - VÀNG KIM)
       Dễ dàng chỉnh sửa trong Flatsome > Theme Options > Style > Colors
       ========================================================================== */
    :root {
      --hl-primary: #0D2B52;       /* Xanh Navy chủ đạo sang trọng */
      --hl-primary-dark: #081C38;  /* Xanh Navy đậm */
      --hl-accent: #D68A12;        /* Vàng kim Hoàng Lân nổi bật */
      --hl-accent-hover: #B8730A;
      --hl-sale-badge: #D68A12;    /* Nền badge giảm giá chuẩn Flatsome */
      --hl-price-red: #C81E1E;     /* Màu giá khuyến mãi nổi bật */
      --hl-text: #222222;
      --hl-muted: #666666;
      --hl-border: #E5E7EB;
      --hl-bg-light: #F7F8FA;
    }

    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      overflow-x: hidden;
      width: 100%;
      max-width: 100%;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      color: var(--hl-text);
      background-color: #FFFFFF;
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      -webkit-font-smoothing: antialiased;
    }

    /* Khung giao diện chuẩn: 98% chiều ngang màn hình trên máy tính, 100% gọn trên điện thoại */
    .hl-container {
      width: 100%;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }

    @media (min-width: 1024px) {
      .hl-container {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* Menu danh mục trên máy tính: chữ nhỏ gọn, viết liền trên 1 hàng, không xuống dòng trong tên danh mục */
    .desktop-nav-list {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: center;
      gap: 2px 6px;
      margin: 0;
      padding: 0;
      list-style: none;
    }

    .desktop-nav-item {
      position: relative;
      flex-shrink: 0;
    }

    .desktop-nav-link {
      display: inline-flex;
      align-items: center;
      gap: 4px;
      white-space: nowrap;
      font-size: 12.5px;
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.01em;
      color: #FFFFFF;
      padding: 10px 9px;
      transition: background-color 0.2s ease, color 0.2s ease;
      text-decoration: none;
      border-radius: 6px;
    }

    @media (min-width: 1280px) {
      .desktop-nav-link {
        font-size: 13px;
        padding: 11px 13px;
      }
    }

    .desktop-nav-link:hover,
    .desktop-nav-link.active {
      color: #FCD34D;
      background-color: rgba(255, 255, 255, 0.08);
    }

    /* Dropdown chuẩn Flatsome */
    .desktop-submenu {
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 250px;
      background: #FFFFFF;
      border: 1px solid var(--hl-border);
      border-top: 3px solid var(--hl-accent);
      border-radius: 0 0 10px 10px;
      box-shadow: 0 12px 28px rgba(13, 43, 82, 0.16);
      padding: 6px 0;
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
      z-index: 60;
      list-style: none;
      margin: 0;
    }

    .desktop-nav-item:hover .desktop-submenu,
    .desktop-nav-item:focus-within .desktop-submenu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    .desktop-submenu a {
      display: block;
      padding: 9px 15px;
      font-size: 13px;
      font-weight: 500;
      color: #1F2937;
      white-space: nowrap;
      text-decoration: none;
      transition: all 0.15s ease;
    }

    .desktop-submenu a:hover {
      background-color: #F3F6FA;
      color: var(--hl-primary);
      padding-left: 19px;
    }

    /* ==========================================================================
       BANNER TỰ TRƯỢT 3 GIÂY - CHUẨN KÍCH THƯỚC:
       - Điện thoại: tỷ lệ 300 × 250 px
       - Máy tính: tỷ lệ 1920 × 1000 px
       - Chữ nổi bật, cách xa viền ảnh banner, không thiếu chữ ở mọi kích thước
       ========================================================================== */
    .hl-banner-wrapper {
      position: relative;
      width: 100%;
      max-width: 100%;
      overflow: hidden;
      border-radius: 12px;
      background-color: var(--hl-primary-dark);
      /* Tỷ lệ chuẩn 300 x 250 cho điện thoại */
      aspect-ratio: 300 / 250;
    }

    @media (min-width: 768px) {
      .hl-banner-wrapper {
        /* Tỷ lệ chuẩn 1920 x 1000 cho máy tính */
        aspect-ratio: 1920 / 1000;
        max-height: 1000px;
      }
    }

    .hl-banner-track {
      display: flex;
      width: 100%;
      height: 100%;
      transition: transform 0.65s cubic-bezier(0.4, 0, 0.2, 1);
    }

    .hl-banner-slide {
      position: relative;
      flex: 0 0 100%;
      width: 100%;
      height: 100%;
      overflow: hidden;
    }

    .hl-banner-bg {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
      object-position: center;
    }

    .hl-banner-overlay {
      position: absolute;
      inset: 0;
      background: linear-gradient(
        105deg,
        rgba(8, 28, 56, 0.93) 0%,
        rgba(13, 43, 82, 0.84) 52%,
        rgba(13, 43, 82, 0.56) 100%
      );
    }

    /* Vùng an toàn cho chữ bên trong banner: cách xa viền ở cả mobile & desktop */
    .hl-banner-safezone {
      position: relative;
      z-index: 10;
      width: 100%;
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: flex-start;
      padding: 26px 32px 34px 32px;
    }

    @media (min-width: 640px) {
      .hl-banner-safezone {
        padding: 36px 52px 44px 52px;
      }
    }

    @media (min-width: 1024px) {
      .hl-banner-safezone {
        padding: 64px 104px;
      }
    }

    @media (min-width: 1440px) {
      .hl-banner-safezone {
        padding: 80px 140px;
      }
    }

    .hl-banner-title {
      font-size: clamp(16px, 4.3vw, 48px);
      line-height: 1.2;
      font-weight: 800;
      color: #FFFFFF;
      text-shadow: 0 2px 12px rgba(0, 0, 0, 0.45);
      letter-spacing: -0.01em;
    }

    .hl-banner-sub {
      font-size: clamp(11px, 2.6vw, 19px);
      line-height: 1.45;
      color: #E5EDF8;
      text-shadow: 0 1px 6px rgba(0, 0, 0, 0.4);
    }

    /* ==========================================================================
       TIÊU ĐỀ DANH MỤC & THẺ SẢN PHẨM CHUẨN FLATSOME
       ========================================================================== */
    .flatsome-section-title {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      border-bottom: 2px solid #ECECEC;
      padding-bottom: 8px;
      margin-bottom: 16px;
      position: relative;
    }

    .flatsome-section-title h2 {
      position: relative;
      margin: 0;
      font-size: 14px;
      font-weight: 700;
      text-transform: uppercase;
      color: var(--hl-primary);
      letter-spacing: 0.02em;
      white-space: nowrap;
    }

    @media (min-width: 768px) {
      .flatsome-section-title h2 {
        font-size: 16px;
      }
    }

    .flatsome-section-title h2::after {
      content: "";
      position: absolute;
      left: 0;
      bottom: -10px;
      width: 100%;
      height: 2px;
      background-color: var(--hl-accent);
    }

    /* Thẻ sản phẩm Flatsome: chữ nhỏ gọn, 2 cột mobile, không cắt chữ tên sản phẩm */
    .flatsome-product-card {
      background: #FFFFFF;
      border: 1px solid #EAECEF;
      border-radius: 10px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      height: 100%;
      transition: box-shadow 0.25s ease, transform 0.25s ease, border-color 0.25s ease;
    }

    .flatsome-product-card:hover {
      box-shadow: 0 8px 24px rgba(13, 43, 82, 0.10);
      border-color: #D2DCE9;
      transform: translateY(-2px);
    }

    .flatsome-product-thumb {
      position: relative;
      width: 100%;
      aspect-ratio: 4 / 3;
      background-color: #F3F5F8;
      overflow: hidden;
      cursor: pointer;
    }

    .flatsome-product-thumb img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.4s ease;
      display: block;
    }

    .flatsome-product-card:hover .flatsome-product-thumb img {
      transform: scale(1.04);
    }

    /* % giảm giá góc trái bên trên chuẩn Flatsome */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      width: 38px;
      height: 38px;
      border-radius: 9999px;
      background-color: var(--hl-sale-badge);
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
      z-index: 5;
      line-height: 1;
    }

    @media (min-width: 640px) {
      .flatsome-sale-badge {
        top: 10px;
        left: 10px;
        width: 42px;
        height: 42px;
        font-size: 12px;
      }
    }

    .flatsome-product-title {
      font-size: 12.5px;
      line-height: 1.38;
      font-weight: 600;
      color: #243B53;
      margin: 0 0 6px 0;
      word-break: break-word;
      overflow-wrap: break-word;
      transition: color 0.15s ease;
    }

    @media (min-width: 640px) {
      .flatsome-product-title {
        font-size: 13.5px;
      }
    }

    .flatsome-product-card:hover .flatsome-product-title {
      color: var(--hl-accent);
    }

    /* Dải danh mục nhanh cuộn ngang mượt trên mobile, gọn trên desktop */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Nút liên hệ nổi bật Zalo, Facebook, Hotline */
    .floating-contact-dock {
      position: fixed;
      right: 12px;
      bottom: 18px;
      z-index: 80;
      display: flex;
      flex-direction: column;
      align-items: flex-end;
      gap: 10px;
    }

    @media (min-width: 768px) {
      .floating-contact-dock {
        right: 20px;
        bottom: 24px;
        gap: 12px;
      }
    }

    .float-btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      border-radius: 9999px;
      color: #FFFFFF;
      font-weight: 700;
      font-size: 13px;
      text-decoration: none;
      box-shadow: 0 6px 18px rgba(0, 0, 0, 0.22);
      transition: transform 0.2s ease, box-shadow 0.2s ease;
      padding: 10px;
    }

    @media (min-width: 768px) {
      .float-btn {
        padding: 9px 15px 9px 11px;
      }
    }

    .float-btn:hover {
      transform: translateY(-2px) scale(1.03);
      box-shadow: 0 10px 24px rgba(0, 0, 0, 0.28);
    }

    .float-btn-label {
      display: none;
      white-space: nowrap;
    }

    @media (min-width: 768px) {
      .float-btn-label {
        display: inline;
      }
    }

    @keyframes pulseRing {
      0% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0.55); }
      70% { box-shadow: 0 0 0 12px rgba(220, 38, 38, 0); }
      100% { box-shadow: 0 0 0 0 rgba(220, 38, 38, 0); }
    }

    .hotline-pulse {
      animation: pulseRing 2s infinite;
    }
  </style>
</head>
<body id="top">

  <!-- ========================================================================
       [UX Builder: Header - 2 Hàng Chuẩn Flatsome]
       Hàng 1: Logo nhỏ gọn + Thanh tìm kiếm + Giỏ hàng (KHÔNG có nút Gọi ngay)
       Hàng 2: Thanh danh mục điều hướng 1 hàng đẹp trên máy tính
       ======================================================================== -->
  <header class="sticky top-0 z-50 bg-white shadow-sm w-full max-w-full">
    <!-- HÀNG TRÊN: Logo, Thanh tìm kiếm, Giỏ hàng -->
    <div class="border-b border-gray-100 bg-white">
      <div class="hl-container py-2 sm:py-2.5 flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút mở menu trên điện thoại -->
        <button
          id="mobileMenuOpenBtn"
          type="button"
          aria-label="Mở danh mục"
          class="lg:hidden flex items-center justify-center w-10 h-10 rounded-lg border border-gray-200 text-[#0D2B52] hover:bg-gray-50 flex-shrink-0"
        >
          <i class="fa-solid fa-bars text-lg"></i>
        </button>

        <!-- Logo nhỏ gọn + Tên thương hiệu -->
        <a href="#top" onclick="resetCategoryFilter(event)" class="flex items-center gap-2 sm:gap-2.5 flex-shrink-0 group">
          <img
            src="https://drive.google.com/thumbnail?id=1t2hdWGH4CXohwIKw8HmEIFJyz_5WvCG1&sz=w400"
            data-fallback="https://lh3.googleusercontent.com/d/1t2hdWGH4CXohwIKw8HmEIFJyz_5WvCG1"
            onerror="handleImgError(this, 'HOANG LAN')"
            alt="Logo Công Ty TNHH Vận Tải Du Lịch Hoàng Lân"
            class="h-9 sm:h-11 w-auto max-w-[110px] sm:max-w-[140px] object-contain rounded-md"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-[13px] md:text-[14px] font-extrabold text-[#0D2B52] tracking-tight group-hover:text-[#D68A12] transition-colors">
              HOÀNG LÂN TRAVEL
            </span>
            <span class="text-[10.5px] font-medium text-gray-500">
              hoanglan.com • Đà Nẵng
            </span>
          </div>
        </a>

        <!-- Thanh tìm kiếm sản phẩm/dịch vụ -->
        <form id="headerSearchForm" class="flex-1 max-w-xl mx-1 sm:mx-3" onsubmit="handleSearchSubmit(event)">
          <div class="relative flex items-center w-full">
            <input
              id="headerSearchInput"
              type="text"
              placeholder="Tìm xe: Vios, Mazda 3, Xpander, VF5, sân bay..."
              class="w-full h-9 sm:h-10 pl-3 sm:pl-4 pr-10 text-xs sm:text-sm bg-[#F5F7FA] border border-gray-200 rounded-full focus:outline-none focus:border-[#0D2B52] focus:bg-white transition-all"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 sm:w-8 sm:h-8 rounded-full bg-[#0D2B52] hover:bg-[#D68A12] text-white flex items-center justify-center transition-colors"
            >
              <i class="fa-solid fa-magnifying-glass text-xs"></i>
            </button>
          </div>
        </form>

        <!-- Nút Giỏ hàng / Danh sách xe đặt -->
        <button
          id="openCartBtn"
          type="button"
          onclick="toggleCartDrawer(true)"
          class="relative flex items-center gap-2 px-2.5 sm:px-3.5 h-9 sm:h-10 rounded-full border border-gray-200 bg-white hover:border-[#D68A12] hover:bg-[#FFFBF2] text-[#0D2B52] transition-all flex-shrink-0"
        >
          <span class="relative flex items-center justify-center">
            <i class="fa-solid fa-bag-shopping text-base sm:text-lg text-[#0D2B52]"></i>
            <span
              id="cartBadgeCount"
              class="absolute -top-2 -right-2.5 min-w-[18px] h-[18px] px-1 rounded-full bg-[#D68A12] text-white text-[10px] font-bold flex items-center justify-center"
            >0</span>
          </span>
          <span class="hidden md:inline text-xs font-semibold whitespace-nowrap">Giỏ đặt xe</span>
        </button>
      </div>
    </div>

    <!-- HÀNG DƯỚI: Danh mục điều hướng chính (1 hàng gọn đẹp trên máy tính) -->
    <nav class="hidden lg:block bg-[#0D2B52] w-full" aria-label="Danh mục chính">
      <div class="hl-container">
        <ul class="desktop-nav-list">
          <li class="desktop-nav-item">
            <a href="#top" onclick="resetCategoryFilter(event)" class="desktop-nav-link active">Trang chủ</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#gioi-thieu" class="desktop-nav-link">Giới thiệu</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#sec-4cho" onclick="filterByGroup('tu-lai', 'Thuê xe tự lái', event)" class="desktop-nav-link">
              Thuê xe tự lái <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <ul class="desktop-submenu">
              <li><a href="#sec-4cho" onclick="scrollToCategory('sec-4cho', event)">Thuê xe 4 chỗ tự lái</a></li>
              <li><a href="#sec-5cho" onclick="scrollToCategory('sec-5cho', event)">Thuê xe 5 chỗ tự lái</a></li>
              <li><a href="#sec-7cho" onclick="scrollToCategory('sec-7cho', event)">Thuê xe 7 chỗ tự lái</a></li>
              <li><a href="#sec-xedien" onclick="scrollToCategory('sec-xedien', event)">Thuê xe điện (VinFast VF5, VF6, VF7...)</a></li>
              <li><a href="#filtered-results-bar" onclick="filterByTransmission(event)">Thuê xe số sàn / Số tự động</a></li>
            </ul>
          </li>
          <li class="desktop-nav-item">
            <a href="#sec-cotai" onclick="scrollToCategory('sec-cotai', event)" class="desktop-nav-link">
              Thuê xe có tài xế <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <ul class="desktop-submenu">
              <li><a href="#sec-cotai" onclick="openProductById('ct-4cho', event)">Thuê xe 4 chỗ có tài</a></li>
              <li><a href="#sec-cotai" onclick="openProductById('ct-7cho', event)">Thuê xe 7 chỗ có tài</a></li>
              <li><a href="#sec-cotai" onclick="openProductById('ct-16cho', event)">Thuê xe 16 chỗ</a></li>
              <li><a href="#sec-cotai" onclick="openProductById('ct-29cho', event)">Thuê xe 29 chỗ</a></li>
              <li><a href="#sec-cotai" onclick="openProductById('ct-limousine', event)">Thuê xe Limousine cao cấp</a></li>
            </ul>
          </li>
          <li class="desktop-nav-item">
            <a href="#sec-dichvu" onclick="scrollToCategory('sec-dichvu', event)" class="desktop-nav-link">
              Dịch vụ &amp; Tuyến điểm <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <ul class="desktop-submenu">
              <li><a href="#sec-dichvu" onclick="openProductById('dv-sanbay', event)">Đưa đón sân bay Đà Nẵng</a></li>
              <li><a href="#sec-dichvu" onclick="openProductById('dv-hoian', event)">Thuê xe đi Hội An – Cù Lao Chàm</a></li>
              <li><a href="#sec-dichvu" onclick="openProductById('dv-bana', event)">Thuê xe đi Bà Nà Hills – Núi Thần Tài</a></li>
              <li><a href="#sec-dichvu" onclick="openProductById('dv-hue', event)">Thuê xe đi Huế – Lăng Cô</a></li>
              <li><a href="#sec-dichvu" onclick="openProductById('dv-cuoihoi', event)">Thuê xe cưới hỏi / Sự kiện</a></li>
              <li><a href="#sec-dichvu" onclick="openProductById('dv-theothang', event)">Thuê xe theo tháng</a></li>
            </ul>
          </li>
          <li class="desktop-nav-item">
            <a href="#bang-gia" class="desktop-nav-link">Bảng giá</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#tin-tuc" class="desktop-nav-link">Tin tức</a>
          </li>
          <li class="desktop-nav-item">
            <a href="#lien-he" class="desktop-nav-link">Liên hệ</a>
          </li>
        </ul>
      </div>
    </nav>
  </header>

  <!-- MENU TRƯỢT TRÊN ĐIỆN THOẠI (MOBILE DRAWER) -->
  <div id="mobileMenuOverlay" class="fixed inset-0 bg-black/50 z-[90] hidden" onclick="toggleMobileMenu(false)"></div>
  <aside
    id="mobileMenuDrawer"
    class="fixed top-0 left-0 bottom-0 w-[84%] max-w-[320px] bg-white z-[95] transform -translate-x-full transition-transform duration-300 flex flex-col shadow-2xl"
    aria-label="Menu điện thoại"
  >
    <div class="flex items-center justify-between px-4 py-3 bg-[#0D2B52] text-white">
      <div class="flex items-center gap-2">
        <img
          src="https://drive.google.com/thumbnail?id=1t2hdWGH4CXohwIKw8HmEIFJyz_5WvCG1&sz=w200"
          data-fallback="https://lh3.googleusercontent.com/d/1t2hdWGH4CXohwIKw8HmEIFJyz_5WvCG1"
          onerror="handleImgError(this, 'HL')"
          alt="Hoàng Lân"
          class="h-8 w-auto bg-white rounded p-0.5 object-contain"
        />
        <span class="text-xs font-bold tracking-wide">HOÀNG LÂN TRAVEL</span>
      </div>
      <button type="button" onclick="toggleMobileMenu(false)" aria-label="Đóng menu" class="w-8 h-8 flex items-center justify-center rounded-full bg-white/10 text-white">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto py-2 px-3 space-y-1 text-sm">
      <a href="#top" onclick="resetCategoryFilter(event); toggleMobileMenu(false);" class="block px-3 py-2.5 rounded-lg font-semibold text-[#0D2B52] hover:bg-gray-100">Trang chủ</a>
      <a href="#gioi-thieu" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-gray-100">Giới thiệu</a>

      <!-- Accordion Thuê xe tự lái -->
      <div class="border-t border-gray-100 pt-1">
        <button type="button" onclick="toggleSubAccordion('mob-sub-1')" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-gray-100">
          <span>Thuê xe tự lái</span>
          <i class="fa-solid fa-chevron-down text-xs text-gray-400"></i>
        </button>
        <div id="mob-sub-1" class="pl-4 pb-1 space-y-1 text-xs text-gray-600">
          <a href="#sec-4cho" onclick="scrollToCategory('sec-4cho', event); toggleMobileMenu(false);" class="block py-2 px-2 rounded hover:bg-gray-50">• Thuê xe 4 chỗ tự lái</a>
          <a href="#sec-5cho" onclick="scrollToCategory('sec-5cho', event); toggleMobileMenu(false);" class="block py-2 px-2 rounded hover:bg-gray-50">• Thuê xe 5 chỗ tự lái</a>
          <a href="#sec-7cho" onclick="scrollToCategory('sec-7cho', event); toggleMobileMenu(false);" class="block py-2 px-2 rounded hover:bg-gray-50">• Thuê xe 7 chỗ tự lái</a>
          <a href="#sec-xedien" onclick="scrollToCategory('sec-xedien', event); toggleMobileMenu(false);" class="block py-2 px-2 rounded hover:bg-gray-50">• Thuê xe điện VinFast</a>
          <a href="#filtered-results-bar" onclick="filterByTransmission(event); toggleMobileMenu(false);" class="block py-2 px-2 rounded hover:bg-gray-50">• Thuê xe số sàn / Số tự động</a>
        </div>
      </div>

      <!-- Accordion Thuê xe có tài xế -->
      <div class="border-t border-gray-100 pt-1">
        <button type="button" onclick="toggleSubAccordion('mob-sub-2')" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-gray-100">
          <span>Thuê xe có tài xế</span>
          <i class="fa-solid fa-chevron-down text-xs text-gray-400"></i>
        </button>
        <div id="mob-sub-2" class="hidden pl-4 pb-1 space-y-1 text-xs text-gray-600">
          <a href="#sec-cotai" onclick="scrollToCategory('sec-cotai', event); toggleMobileMenu(false);" class="block py-2 px-2 rounded hover:bg-gray-50">• Thuê xe 4 chỗ có tài</a>
          <a href="#sec-cotai" onclick="scrollToCategory('sec-cotai', event); toggleMobileMenu(false);" class="block py-2 px-2 rounded hover:bg-gray-50">• Thuê xe 7 chỗ có tài</a>
          <a href="#sec-cotai" onclick="scrollToCategory('sec-cotai', event); toggleMobileMenu(false);" class="block py-2 px-2 rounded hover:bg-gray-50">• Thuê xe 16 chỗ</a>
          <a href="#sec-cotai" onclick="scrollToCategory('sec-cotai', event); toggleMobileMenu(false);" class="block py-2 px-2 rounded hover:bg-gray-50">• Thuê xe 29 chỗ</a>
          <a href="#sec-cotai" onclick="scrollToCategory('sec-cotai', event); toggleMobileMenu(false);" class="block py-2 px-2 rounded hover:bg-gray-50">• Thuê xe Limousine cao cấp</a>
        </div>
      </div>

      <!-- Accordion Dịch vụ & Tuyến điểm -->
      <div class="border-t border-gray-100 pt-1">
        <button type="button" onclick="toggleSubAccordion('mob-sub-3')" class="w-full flex items-center justify-between px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-gray-100">
          <span>Dịch vụ &amp; Tuyến điểm</span>
          <i class="fa-solid fa-chevron-down text-xs text-gray-400"></i>
        </button>
        <div id="mob-sub-3" class="hidden pl-4 pb-1 space-y-1 text-xs text-gray-600">
          <a href="#sec-dichvu" onclick="scrollToCategory('sec-dichvu', event); toggleMobileMenu(false);" class="block py-2 px-2 rounded hover:bg-gray-50">• Đưa đón sân bay Đà Nẵng</a>
          <a href="#sec-dichvu" onclick="scrollToCategory('sec-dichvu', event); toggleMobileMenu(false);" class="block py-2 px-2 rounded hover:bg-gray-50">• Thuê xe đi Hội An – Cù Lao Chàm</a>
          <a href="#sec-dichvu" onclick="scrollToCategory('sec-dichvu', event); toggleMobileMenu(false);" class="block py-2 px-2 rounded hover:bg-gray-50">• Thuê xe đi Bà Nà Hills – Núi Thần Tài</a>
          <a href="#sec-dichvu" onclick="scrollToCategory('sec-dichvu', event); toggleMobileMenu(false);" class="block py-2 px-2 rounded hover:bg-gray-50">• Thuê xe đi Huế – Lăng Cô</a>
          <a href="#sec-dichvu" onclick="scrollToCategory('sec-dichvu', event); toggleMobileMenu(false);" class="block py-2 px-2 rounded hover:bg-gray-50">• Thuê xe cưới hỏi / Sự kiện</a>
          <a href="#sec-dichvu" onclick="scrollToCategory('sec-dichvu', event); toggleMobileMenu(false);" class="block py-2 px-2 rounded hover:bg-gray-50">• Thuê xe theo tháng</a>
        </div>
      </div>

      <a href="#bang-gia" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-gray-100 border-t border-gray-100">Bảng giá</a>
      <a href="#tin-tuc" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-gray-100">Tin tức</a>
      <a href="#lien-he" onclick="toggleMobileMenu(false)" class="block px-3 py-2.5 rounded-lg font-semibold text-gray-800 hover:bg-gray-100">Liên hệ</a>
    </div>

    <div class="p-3 bg-[#F7F8FA] border-t border-gray-200 text-xs text-gray-600">
      <p class="font-bold text-[#0D2B52]">CÔNG TY TNHH VẬN TẢI DU LỊCH HOÀNG LÂN</p>
      <p class="mt-1"><i class="fa-solid fa-location-dot text-[#D68A12] mr-1"></i> Hòa Tiến, Đà Nẵng</p>
      <p class="mt-0.5"><i class="fa-solid fa-phone text-[#D68A12] mr-1"></i> Hotline: <a href="tel:0905662432" class="font-bold text-[#0D2B52]">0905.662.432</a></p>
    </div>
  </aside>

  <!-- ========================================================================
       NỘI DUNG CHÍNH TRANG CHỦ (CHIỀU NGANG 98% TRÊN MÁY TÍNH)
       ======================================================================== -->
  <main class="w-full max-w-full">

    <!-- [UX Builder: Slider - 2 Banner tự trượt 3 giây, 1920x1000 PC & 300x250 Mobile] -->
    <section class="hl-container pt-2.5 sm:pt-3.5 pb-3">
      <div id="heroSlider" class="hl-banner-wrapper shadow-md">
        <div id="heroSliderTrack" class="hl-banner-track">
          <!-- BANNER 1: THUÊ XE TỰ LÁI & XE ĐIỆN VINFAST -->
          <div class="hl-banner-slide">
            <img
              src="https://drive.google.com/thumbnail?id=1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T&sz=w1600"
              data-fallback="https://lh3.googleusercontent.com/d/1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T"
              onerror="handleImgError(this, 'HOANG LAN TRAVEL')"
              alt="Thuê xe tự lái 4-5-7 chỗ và xe điện VinFast tại Đà Nẵng"
              class="hl-banner-bg"
            />
            <div class="hl-banner-overlay"></div>
            <div class="hl-banner-safezone">
              <div class="max-w-full md:max-w-[74%] lg:max-w-[66%] space-y-2 sm:space-y-3 md:space-y-5">
                <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-[#FCD34D]">
                  CÔNG TY TNHH VẬN TẢI DU LỊCH HOÀNG LÂN
                </p>
                <h1 class="hl-banner-title">
                  THUÊ XE TỰ LÁI &amp; XE ĐIỆN VINFAST ĐÀ NẴNG
                </h1>
                <p class="hl-banner-sub">
                  Dàn xe 4 – 5 – 7 chỗ đời mới, sạch đẹp. Giao nhận tận nơi sân bay &amp; nội thành. Thủ tục nhanh gọn, giá minh bạch.
                </p>
                <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                  <a
                    href="#sec-4cho"
                    onclick="scrollToCategory('sec-4cho', event)"
                    class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-[#D68A12] hover:bg-[#B8730A] text-white text-[11px] sm:text-xs md:text-sm font-bold shadow transition-colors"
                  >
                    Xem Xe Tự Lái <i class="fa-solid fa-arrow-right text-[10px]"></i>
                  </a>
                  <a
                    href="#bao-gia"
                    class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[11px] sm:text-xs md:text-sm font-semibold backdrop-blur-sm transition-colors"
                  >
                    Nhận Báo Giá Nhanh
                  </a>
                </div>
              </div>
            </div>
          </div>

          <!-- BANNER 2: THUÊ XE CÓ TÀI XẾ & TUYẾN DU LỊCH MIỀN TRUNG -->
          <div class="hl-banner-slide">
            <img
              src="https://drive.google.com/thumbnail?id=1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG&sz=w1600"
              data-fallback="https://lh3.googleusercontent.com/d/1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG"
              onerror="handleImgError(this, 'LIMOUSINE HOANG LAN')"
              alt="Thuê xe có tài xế 4-29 chỗ và Limousine cao cấp Đà Nẵng"
              class="hl-banner-bg"
            />
            <div class="hl-banner-overlay"></div>
            <div class="hl-banner-safezone">
              <div class="max-w-full md:max-w-[74%] lg:max-w-[66%] space-y-2 sm:space-y-3 md:space-y-5">
                <p class="text-[10px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-[#FCD34D]">
                  HOANGLAN.COM • HOTLINE 0905.662.432
                </p>
                <h2 class="hl-banner-title">
                  XE CÓ TÀI XẾ 4 – 29 CHỖ &amp; LIMOUSINE CAO CẤP
                </h2>
                <p class="hl-banner-sub">
                  Đưa đón sân bay Đà Nẵng • Tour Hội An, Bà Nà Hills, Huế – Lăng Cô • Xe cưới hỏi &amp; hợp đồng tháng trọn gói.
                </p>
                <div class="pt-1 sm:pt-2 flex flex-wrap items-center gap-2 sm:gap-3">
                  <a
                    href="#sec-cotai"
                    onclick="scrollToCategory('sec-cotai', event)"
                    class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-[#D68A12] hover:bg-[#B8730A] text-white text-[11px] sm:text-xs md:text-sm font-bold shadow transition-colors"
                  >
                    Xem Xe Có Tài <i class="fa-solid fa-arrow-right text-[10px]"></i>
                  </a>
                  <a
                    href="#sec-dichvu"
                    onclick="scrollToCategory('sec-dichvu', event)"
                    class="inline-flex items-center gap-1.5 px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-6 md:py-3 rounded-lg bg-white/15 hover:bg-white/25 text-white border border-white/40 text-[11px] sm:text-xs md:text-sm font-semibold backdrop-blur-sm transition-colors"
                  >
                    Tuyến Điểm Du Lịch
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Nút chuyển slide trái / phải (gọn sát mép, không đè chữ) -->
        <button
          type="button"
          onclick="moveSlide(-1)"
          aria-label="Banner trước"
          class="hidden sm:flex absolute left-3 top-1/2 -translate-y-1/2 z-20 w-9 h-9 md:w-10 md:h-10 rounded-full bg-black/30 hover:bg-[#D68A12] text-white items-center justify-center transition-colors"
        >
          <i class="fa-solid fa-chevron-left text-xs md:text-sm"></i>
        </button>
        <button
          type="button"
          onclick="moveSlide(1)"
          aria-label="Banner sau"
          class="hidden sm:flex absolute right-3 top-1/2 -translate-y-1/2 z-20 w-9 h-9 md:w-10 md:h-10 rounded-full bg-black/30 hover:bg-[#D68A12] text-white items-center justify-center transition-colors"
        >
          <i class="fa-solid fa-chevron-right text-xs md:text-sm"></i>
        </button>

        <!-- Dấu chấm chỉ báo slide -->
        <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
          <button type="button" onclick="goToSlide(0)" id="bannerDot0" aria-label="Slide 1" class="w-6 h-1.5 rounded-full bg-[#FCD34D] transition-all"></button>
          <button type="button" onclick="goToSlide(1)" id="bannerDot1" aria-label="Slide 2" class="w-2.5 h-1.5 rounded-full bg-white/50 transition-all"></button>
        </div>
      </div>
    </section>

    <!-- [UX Builder: Thanh danh mục nhanh nhỏ gọn tại trang chủ] -->
    <section class="hl-container py-2 sm:py-3">
      <div class="flex items-center gap-2 overflow-x-auto no-scrollbar pb-1 lg:flex-wrap lg:justify-center">
        <button type="button" onclick="resetCategoryFilter(event)" class="quick-cat-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-xs font-semibold whitespace-nowrap bg-[#0D2B52] text-white border border-[#0D2B52] transition-colors">
          Tất cả xe &amp; dịch vụ
        </button>
        <button type="button" onclick="scrollToCategory('sec-4cho', event)" class="quick-cat-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-xs font-semibold whitespace-nowrap bg-[#F5F7FA] hover:bg-[#0D2B52] hover:text-white text-[#0D2B52] border border-gray-200 transition-colors">
          Xe 4 chỗ tự lái
        </button>
        <button type="button" onclick="scrollToCategory('sec-5cho', event)" class="quick-cat-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-xs font-semibold whitespace-nowrap bg-[#F5F7FA] hover:bg-[#0D2B52] hover:text-white text-[#0D2B52] border border-gray-200 transition-colors">
          Xe 5 chỗ tự lái
        </button>
        <button type="button" onclick="scrollToCategory('sec-7cho', event)" class="quick-cat-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-xs font-semibold whitespace-nowrap bg-[#F5F7FA] hover:bg-[#0D2B52] hover:text-white text-[#0D2B52] border border-gray-200 transition-colors">
          Xe 7 chỗ tự lái
        </button>
        <button type="button" onclick="scrollToCategory('sec-xedien', event)" class="quick-cat-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-xs font-semibold whitespace-nowrap bg-[#F5F7FA] hover:bg-[#0D2B52] hover:text-white text-[#0D2B52] border border-gray-200 transition-colors">
          Xe điện VinFast
        </button>
        <button type="button" onclick="filterByTransmission(event)" class="quick-cat-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-xs font-semibold whitespace-nowrap bg-[#F5F7FA] hover:bg-[#0D2B52] hover:text-white text-[#0D2B52] border border-gray-200 transition-colors">
          Số sàn / Số tự động
        </button>
        <button type="button" onclick="scrollToCategory('sec-cotai', event)" class="quick-cat-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-xs font-semibold whitespace-nowrap bg-[#F5F7FA] hover:bg-[#0D2B52] hover:text-white text-[#0D2B52] border border-gray-200 transition-colors">
          Thuê xe có tài xế
        </button>
        <button type="button" onclick="scrollToCategory('sec-dichvu', event)" class="quick-cat-btn px-3 py-1.5 rounded-full text-[11.5px] sm:text-xs font-semibold whitespace-nowrap bg-[#F5F7FA] hover:bg-[#0D2B52] hover:text-white text-[#0D2B52] border border-gray-200 transition-colors">
          Dịch vụ &amp; Tuyến điểm
        </button>
      </div>
    </section>

    <!-- KHU VỰC HIỂN THỊ KẾT QUẢ TÌM KIẾM HOẶC LỌC THEO DANH MỤC (Ẩn mặc định) -->
    <section id="filtered-results-bar" class="hl-container py-4 hidden">
      <div class="flex flex-wrap items-center justify-between gap-2 bg-[#F5F7FA] border border-gray-200 rounded-xl px-4 py-3 mb-4">
        <div>
          <h2 id="filteredHeading" class="text-sm sm:text-base font-bold text-[#0D2B52]">Kết quả tìm kiếm</h2>
          <p id="filteredSubtext" class="text-xs text-gray-500 mt-0.5"></p>
        </div>
        <button type="button" onclick="resetCategoryFilter(event)" class="px-3 py-1.5 rounded-lg bg-[#0D2B52] text-white text-xs font-semibold hover:bg-[#D68A12] transition-colors">
          <i class="fa-solid fa-rotate-left mr-1"></i> Xem toàn bộ trang chủ
        </button>
      </div>
      <div id="filteredGrid" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
    </section>

    <!-- ======================================================================
         DANH MỤC SẢN PHẨM CHÍNH TRÊN TRANG CHỦ (CHUẨN FLATSOME 2 CỘT MOBILE / 4 CỘT PC)
         ====================================================================== -->
    <div id="homepageCatalogWrapper">

      <!-- 1. THUÊ XE 4 CHỖ TỰ LÁI -->
      <section id="sec-4cho" class="hl-container py-5 sm:py-6 scroll-mt-28">
        <div class="flatsome-section-title">
          <h2>Thuê xe 4 chỗ tự lái</h2>
          <a href="#bao-gia" class="text-xs font-semibold text-[#D68A12] hover:text-[#0D2B52] whitespace-nowrap">Báo giá nhanh <i class="fa-solid fa-angle-right"></i></a>
        </div>
        <div id="grid-4cho" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </section>

      <!-- 2. THUÊ XE 5 CHỖ TỰ LÁI -->
      <section id="sec-5cho" class="hl-container py-5 sm:py-6 scroll-mt-28">
        <div class="flatsome-section-title">
          <h2>Thuê xe 5 chỗ tự lái</h2>
          <a href="#bao-gia" class="text-xs font-semibold text-[#D68A12] hover:text-[#0D2B52] whitespace-nowrap">Báo giá nhanh <i class="fa-solid fa-angle-right"></i></a>
        </div>
        <div id="grid-5cho" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </section>

      <!-- 3. THUÊ XE 7 CHỖ TỰ LÁI -->
      <section id="sec-7cho" class="hl-container py-5 sm:py-6 scroll-mt-28">
        <div class="flatsome-section-title">
          <h2>Thuê xe 7 chỗ tự lái</h2>
          <a href="#bao-gia" class="text-xs font-semibold text-[#D68A12] hover:text-[#0D2B52] whitespace-nowrap">Báo giá nhanh <i class="fa-solid fa-angle-right"></i></a>
        </div>
        <div id="grid-7cho" class="grid grid-cols-2 md:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </section>

      <!-- 4. THUÊ XE ĐIỆN VINFAST -->
      <section id="sec-xedien" class="hl-container py-5 sm:py-6 scroll-mt-28">
        <div class="flatsome-section-title">
          <h2>Thuê xe điện VinFast</h2>
          <a href="#bao-gia" class="text-xs font-semibold text-[#D68A12] hover:text-[#0D2B52] whitespace-nowrap">VF5 • VF6 • VF7 • VF8 <i class="fa-solid fa-angle-right"></i></a>
        </div>
        <div id="grid-xedien" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </section>

      <!-- 5. THUÊ XE CÓ TÀI XẾ -->
      <section id="sec-cotai" class="hl-container py-5 sm:py-6 scroll-mt-28">
        <div class="flatsome-section-title">
          <h2>Thuê xe có tài xế</h2>
          <a href="#bao-gia" class="text-xs font-semibold text-[#D68A12] hover:text-[#0D2B52] whitespace-nowrap">4 chỗ – 29 chỗ – Limousine <i class="fa-solid fa-angle-right"></i></a>
        </div>
        <div id="grid-cotai" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-2.5 sm:gap-4"></div>
      </section>

      <!-- 6. DỊCH VỤ & TUYẾN ĐIỂM -->
      <section id="sec-dichvu" class="hl-container py-5 sm:py-6 scroll-mt-28">
        <div class="flatsome-section-title">
          <h2>Dịch vụ &amp; Tuyến điểm</h2>
          <a href="#bao-gia" class="text-xs font-semibold text-[#D68A12] hover:text-[#0D2B52] whitespace-nowrap">Trọn gói giá tốt <i class="fa-solid fa-angle-right"></i></a>
        </div>
        <div id="grid-dichvu" class="grid grid-cols-2 md:grid-cols-3 lg:grid-cols-6 gap-2.5 sm:gap-4"></div>
      </section>

    </div>

    <!-- ======================================================================
         [UX Builder: Section - Giới thiệu ngắn gọn về công ty]
         ====================================================================== -->
    <section id="gioi-thieu" class="bg-[#F7F8FA] border-y border-gray-200 py-8 sm:py-10 my-4 scroll-mt-28">
      <div class="hl-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-7 space-y-3">
            <h2 class="text-base sm:text-xl font-extrabold text-[#0D2B52] uppercase">
              Về CÔNG TY TNHH VẬN TẢI DU LỊCH HOÀNG LÂN
            </h2>
            <p class="text-xs sm:text-sm text-gray-700 leading-relaxed">
              Tọa lạc tại <strong>Hòa Tiến, Đà Nẵng</strong>, <strong>Vận Tải Du Lịch Hoàng Lân (hoanglan.com)</strong> là đơn vị chuyên cung cấp dịch vụ cho thuê xe ô tô tự lái (số tự động &amp; số sàn), xe điện VinFast thế hệ mới, thuê xe du lịch có tài xế từ 4 đến 29 chỗ, xe Limousine cao cấp và xe đưa đón sân bay Đà Nẵng đi Hội An, Bà Nà Hills, Huế – Lăng Cô.
            </p>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
              <div class="bg-white border border-gray-200 rounded-xl p-3 text-center">
                <i class="fa-solid fa-car-side text-[#D68A12] text-lg mb-1"></i>
                <p class="text-xs font-bold text-[#0D2B52]">Xe Đời Mới</p>
                <p class="text-[11px] text-gray-500">Bảo dưỡng định kỳ</p>
              </div>
              <div class="bg-white border border-gray-200 rounded-xl p-3 text-center">
                <i class="fa-solid fa-file-signature text-[#D68A12] text-lg mb-1"></i>
                <p class="text-xs font-bold text-[#0D2B52]">Thủ Tục Nhanh</p>
                <p class="text-[11px] text-gray-500">Giao nhận tận nơi</p>
              </div>
              <div class="bg-white border border-gray-200 rounded-xl p-3 text-center">
                <i class="fa-solid fa-hand-holding-dollar text-[#D68A12] text-lg mb-1"></i>
                <p class="text-xs font-bold text-[#0D2B52]">Giá Minh Bạch</p>
                <p class="text-[11px] text-gray-500">Không phí ẩn</p>
              </div>
              <div class="bg-white border border-gray-200 rounded-xl p-3 text-center">
                <i class="fa-solid fa-headset text-[#D68A12] text-lg mb-1"></i>
                <p class="text-xs font-bold text-[#0D2B52]">Hỗ Trợ 24/7</p>
                <p class="text-[11px] text-gray-500">0905.662.432</p>
              </div>
            </div>
          </div>

          <div class="lg:col-span-5">
            <div class="bg-white border border-gray-200 rounded-xl p-4 sm:p-5 shadow-sm">
              <div class="flex items-center gap-3 pb-3 border-b border-gray-100">
                <img
                  src="https://drive.google.com/thumbnail?id=1t2hdWGH4CXohwIKw8HmEIFJyz_5WvCG1&sz=w300"
                  data-fallback="https://lh3.googleusercontent.com/d/1t2hdWGH4CXohwIKw8HmEIFJyz_5WvCG1"
                  onerror="handleImgError(this, 'HOANG LAN')"
                  alt="Logo Hoàng Lân"
                  class="h-12 w-auto object-contain rounded"
                />
                <div>
                  <h3 class="text-xs sm:text-sm font-bold text-[#0D2B52]">CÔNG TY TNHH VẬN TẢI DU LỊCH HOÀNG LÂN</h3>
                  <p class="text-[11px] text-gray-500">MST: 0402310001 • hoanglan.com</p>
                </div>
              </div>
              <ul class="mt-3 space-y-2 text-xs sm:text-sm text-gray-700">
                <li class="flex items-start gap-2">
                  <i class="fa-solid fa-check text-[#D68A12] mt-1"></i>
                  <span>Hỗ trợ giao nhận xe miễn phí tại sân bay Đà Nẵng, ga tàu &amp; khách sạn.</span>
                </li>
                <li class="flex items-start gap-2">
                  <i class="fa-solid fa-check text-[#D68A12] mt-1"></i>
                  <span>Đầy đủ lựa chọn hộp số sàn (MT), số tự động (AT) và xe điện VinFast.</span>
                </li>
                <li class="flex items-start gap-2">
                  <i class="fa-solid fa-check text-[#D68A12] mt-1"></i>
                  <span>Tài xế bản địa rành đường, phục vụ lịch sự, đúng giờ.</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         [UX Builder: Section - Bảng giá tham khảo]
         ====================================================================== -->
    <section id="bang-gia" class="hl-container py-6 scroll-mt-28">
      <div class="flatsome-section-title">
        <h2>Bảng giá thuê xe tham khảo</h2>
        <span class="text-xs text-gray-500 whitespace-nowrap">Cập nhật mới nhất</span>
      </div>
      <div class="overflow-x-auto border border-gray-200 rounded-xl bg-white">
        <table class="w-full text-left border-collapse text-xs sm:text-sm">
          <thead>
            <tr class="bg-[#0D2B52] text-white">
              <th class="py-3 px-3 sm:px-4 font-semibold">Hạng mục / Dòng xe</th>
              <th class="py-3 px-3 sm:px-4 font-semibold">Phân loại</th>
              <th class="py-3 px-3 sm:px-4 font-semibold">Giá gốc</th>
              <th class="py-3 px-3 sm:px-4 font-semibold">Giá ưu đãi</th>
              <th class="py-3 px-3 sm:px-4 font-semibold text-right">Đặt nhanh</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-gray-100">
            <tr class="hover:bg-[#F9FAFB]">
              <td class="py-2.5 px-3 sm:px-4 font-medium text-[#0D2B52]">Xe 4 chỗ tự lái (Vios, Cerato, Mazda 3, Elantra)</td>
              <td class="py-2.5 px-3 sm:px-4 text-gray-600">Số tự động / Số sàn</td>
              <td class="py-2.5 px-3 sm:px-4 text-gray-400 line-through">750.000đ – 900.000đ</td>
              <td class="py-2.5 px-3 sm:px-4 font-bold text-[#C81E1E]">650.000đ – 750.000đ/ngày</td>
              <td class="py-2.5 px-3 sm:px-4 text-right"><a href="#bao-gia" onclick="prefillQuote('Thuê xe 4 chỗ tự lái')" class="text-xs font-semibold text-[#D68A12] hover:underline">Đặt ngay</a></td>
            </tr>
            <tr class="hover:bg-[#F9FAFB]">
              <td class="py-2.5 px-3 sm:px-4 font-medium text-[#0D2B52]">Xe 5 chỗ gầm cao (Peugeot 3008, CX-5, CX-3, Sonet)</td>
              <td class="py-2.5 px-3 sm:px-4 text-gray-600">Số tự động AT</td>
              <td class="py-2.5 px-3 sm:px-4 text-gray-400 line-through">950.000đ – 1.350.000đ</td>
              <td class="py-2.5 px-3 sm:px-4 font-bold text-[#C81E1E]">800.000đ – 1.150.000đ/ngày</td>
              <td class="py-2.5 px-3 sm:px-4 text-right"><a href="#bao-gia" onclick="prefillQuote('Thuê xe 5 chỗ tự lái')" class="text-xs font-semibold text-[#D68A12] hover:underline">Đặt ngay</a></td>
            </tr>
            <tr class="hover:bg-[#F9FAFB]">
              <td class="py-2.5 px-3 sm:px-4 font-medium text-[#0D2B52]">Xe 7 chỗ tự lái (Xpander, Sorento, Sedona, Carnival)</td>
              <td class="py-2.5 px-3 sm:px-4 text-gray-600">Số tự động AT</td>
              <td class="py-2.5 px-3 sm:px-4 text-gray-400 line-through">1.050.000đ – 2.200.000đ</td>
              <td class="py-2.5 px-3 sm:px-4 font-bold text-[#C81E1E]">900.000đ – 1.850.000đ/ngày</td>
              <td class="py-2.5 px-3 sm:px-4 text-right"><a href="#bao-gia" onclick="prefillQuote('Thuê xe 7 chỗ tự lái')" class="text-xs font-semibold text-[#D68A12] hover:underline">Đặt ngay</a></td>
            </tr>
            <tr class="hover:bg-[#F9FAFB]">
              <td class="py-2.5 px-3 sm:px-4 font-medium text-[#0D2B52]">Xe điện VinFast (VF5, VF6, VF7, VF8)</td>
              <td class="py-2.5 px-3 sm:px-4 text-gray-600">Xe điện tự lái</td>
              <td class="py-2.5 px-3 sm:px-4 text-gray-400 line-through">850.000đ – 1.450.000đ</td>
              <td class="py-2.5 px-3 sm:px-4 font-bold text-[#C81E1E]">700.000đ – 1.250.000đ/ngày</td>
              <td class="py-2.5 px-3 sm:px-4 text-right"><a href="#bao-gia" onclick="prefillQuote('Thuê xe điện VinFast')" class="text-xs font-semibold text-[#D68A12] hover:underline">Đặt ngay</a></td>
            </tr>
            <tr class="hover:bg-[#F9FAFB]">
              <td class="py-2.5 px-3 sm:px-4 font-medium text-[#0D2B52]">Xe có tài xế (4 chỗ, 7 chỗ, 16 chỗ, 29 chỗ, Limousine)</td>
              <td class="py-2.5 px-3 sm:px-4 text-gray-600">Trọn gói tài xế</td>
              <td class="py-2.5 px-3 sm:px-4 text-gray-400 line-through">1.100.000đ – 3.500.000đ</td>
              <td class="py-2.5 px-3 sm:px-4 font-bold text-[#C81E1E]">950.000đ – 2.950.000đ/ngày</td>
              <td class="py-2.5 px-3 sm:px-4 text-right"><a href="#bao-gia" onclick="prefillQuote('Thuê xe có tài xế')" class="text-xs font-semibold text-[#D68A12] hover:underline">Đặt ngay</a></td>
            </tr>
            <tr class="hover:bg-[#F9FAFB]">
              <td class="py-2.5 px-3 sm:px-4 font-medium text-[#0D2B52]">Đưa đón sân bay Đà Nẵng / Hội An / Bà Nà / Huế</td>
              <td class="py-2.5 px-3 sm:px-4 text-gray-600">Tuyến điểm</td>
              <td class="py-2.5 px-3 sm:px-4 text-gray-400 line-through">300.000đ – 1.500.000đ</td>
              <td class="py-2.5 px-3 sm:px-4 font-bold text-[#C81E1E]">Chỉ từ 250.000đ/lượt</td>
              <td class="py-2.5 px-3 sm:px-4 text-right"><a href="#bao-gia" onclick="prefillQuote('Đưa đón sân bay / Tuyến du lịch')" class="text-xs font-semibold text-[#D68A12] hover:underline">Đặt ngay</a></td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>

    <!-- ======================================================================
         [UX Builder: Section - Form yêu cầu và báo giá trang chủ]
         ====================================================================== -->
    <section id="bao-gia" class="bg-[#0D2B52] py-8 sm:py-10 my-4 scroll-mt-28">
      <div class="hl-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-5 text-white space-y-3">
            <p class="text-xs font-bold uppercase tracking-widest text-[#FCD34D]">Hỗ trợ tư vấn miễn phí</p>
            <h2 class="text-xl sm:text-2xl font-extrabold leading-tight">
              GỬI YÊU CẦU &amp; NHẬN BÁO GIÁ THUÊ XE NHANH
            </h2>
            <p class="text-xs sm:text-sm text-blue-100 leading-relaxed">
              Quý khách vui lòng để lại thông tin hành trình, dòng xe mong muốn và ngày nhận xe. Nhân viên Hoàng Lân sẽ gọi điện hoặc nhắn Zalo báo giá ưu đãi nhất trong vòng 5 phút.
            </p>
            <div class="pt-2 space-y-2 text-xs sm:text-sm text-blue-50">
              <p><i class="fa-solid fa-phone text-[#FCD34D] w-5"></i> Hotline / Zalo: <a href="tel:0905662432" class="font-bold text-white hover:underline">0905.662.432</a></p>
              <p><i class="fa-solid fa-location-dot text-[#FCD34D] w-5"></i> Địa chỉ: Hòa Tiến, Đà Nẵng</p>
              <p><i class="fa-solid fa-globe text-[#FCD34D] w-5"></i> Website: hoanglan.com</p>
            </div>
          </div>

          <div class="lg:col-span-7">
            <form id="quoteRequestForm" onsubmit="handleQuoteSubmit(event)" class="bg-white rounded-xl p-4 sm:p-6 shadow-lg space-y-3.5">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label for="qName" class="block text-xs font-semibold text-gray-700 mb-1">Họ và tên *</label>
                  <input id="qName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full h-10 px-3 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-[#0D2B52]" />
                </div>
                <div>
                  <label for="qPhone" class="block text-xs font-semibold text-gray-700 mb-1">Số điện thoại / Zalo *</label>
                  <input id="qPhone" type="tel" required placeholder="VD: 0905 662 432" class="w-full h-10 px-3 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-[#0D2B52]" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
                <div>
                  <label for="qService" class="block text-xs font-semibold text-gray-700 mb-1">Dịch vụ / Dòng xe quan tâm *</label>
                  <select id="qService" class="w-full h-10 px-3 text-sm border border-gray-300 rounded-lg bg-white focus:outline-none focus:border-[#0D2B52]">
                    <option value="Thuê xe 4 chỗ tự lái">Thuê xe 4 chỗ tự lái</option>
                    <option value="Thuê xe 5 chỗ tự lái">Thuê xe 5 chỗ tự lái</option>
                    <option value="Thuê xe 7 chỗ tự lái">Thuê xe 7 chỗ tự lái</option>
                    <option value="Thuê xe điện VinFast">Thuê xe điện VinFast (VF5, VF6, VF7...)</option>
                    <option value="Thuê xe số sàn / Số tự động">Thuê xe số sàn / Số tự động</option>
                    <option value="Thuê xe có tài xế">Thuê xe có tài xế (4 - 29 chỗ / Limousine)</option>
                    <option value="Đưa đón sân bay / Tuyến du lịch">Đưa đón sân bay Đà Nẵng / Tuyến du lịch</option>
                    <option value="Thuê xe cưới hỏi / Theo tháng">Thuê xe cưới hỏi / Thuê xe theo tháng</option>
                  </select>
                </div>
                <div>
                  <label for="qDate" class="block text-xs font-semibold text-gray-700 mb-1">Ngày dự kiến nhận xe</label>
                  <input id="qDate" type="date" class="w-full h-10 px-3 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-[#0D2B52]" />
                </div>
              </div>

              <div>
                <label for="qNote" class="block text-xs font-semibold text-gray-700 mb-1">Ghi chú lịch trình / Địa điểm giao nhận xe</label>
                <textarea id="qNote" rows="2" placeholder="VD: Nhận xe tại sân bay Đà Nẵng lúc 9h sáng, đi Hội An - Bà Nà 3 ngày..." class="w-full p-3 text-sm border border-gray-300 rounded-lg focus:outline-none focus:border-[#0D2B52]"></textarea>
              </div>

              <div id="quoteSuccessMsg" class="hidden p-3 rounded-lg bg-green-50 border border-green-200 text-green-800 text-xs sm:text-sm font-medium">
                <i class="fa-solid fa-circle-check mr-1.5 text-green-600"></i>
                Cảm ơn quý khách! Yêu cầu báo giá đã được gửi đến <strong>Vận Tải Du Lịch Hoàng Lân</strong>. Chúng tôi sẽ liên hệ qua SĐT/Zalo trong ít phút.
              </div>

              <button type="submit" class="w-full h-11 rounded-lg bg-[#D68A12] hover:bg-[#B8730A] text-white font-bold text-sm uppercase tracking-wide shadow transition-colors">
                <i class="fa-solid fa-paper-plane mr-1.5"></i> Gửi Yêu Cầu Báo Giá Ngay
              </button>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- ======================================================================
         [UX Builder: Section - Danh mục các bài viết trang chủ (Tin tức)]
         ====================================================================== -->
    <section id="tin-tuc" class="hl-container py-6 scroll-mt-28">
      <div class="flatsome-section-title">
        <h2>Tin tức &amp; Cẩm nang thuê xe</h2>
        <span class="text-xs text-gray-500 whitespace-nowrap">Kinh nghiệm du lịch Đà Nẵng</span>
      </div>
      <div id="blogGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
    </section>

    <!-- ======================================================================
         [UX Builder: Section - Google Map & Fanpage Facebook ngoài trang chủ]
         ====================================================================== -->
    <section id="lien-he" class="bg-[#F7F8FA] border-t border-gray-200 py-8 scroll-mt-28">
      <div class="hl-container">
        <div class="flatsome-section-title">
          <h2>Bản đồ chỉ đường &amp; Fanpage chính thức</h2>
          <span class="text-xs text-gray-500 whitespace-nowrap">Hòa Tiến, Đà Nẵng</span>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 items-stretch">
          <!-- CỘT TRÁI: GOOGLE MAPS HÒA TIẾN, ĐÀ NẴNG -->
          <div class="lg:col-span-7 bg-white border border-gray-200 rounded-xl overflow-hidden shadow-sm flex flex-col">
            <div class="px-4 py-3 border-b border-gray-100 flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <i class="fa-solid fa-map-location-dot text-[#D68A12]"></i>
                <h3 class="text-xs sm:text-sm font-bold text-[#0D2B52] truncate">Bản đồ: CÔNG TY TNHH VẬN TẢI DU LỊCH HOÀNG LÂN – Hòa Tiến, Đà Nẵng</h3>
              </div>
              <a
                href="https://www.google.com/maps/search/?api=1&query=H%C3%B2a+Ti%E1%BA%BFn,+%C4%90%C3%A0+N%E1%BA%B5ng"
                target="_blank"
                rel="noopener noreferrer"
                class="text-xs font-semibold text-[#D68A12] hover:underline whitespace-nowrap"
              >
                Mở bản đồ <i class="fa-solid fa-arrow-up-right-from-square text-[10px]"></i>
              </a>
            </div>
            <div class="w-full h-[300px] sm:h-[340px] flex-1 bg-gray-100">
              <iframe
                title="Bản đồ Google Maps Hòa Tiến Đà Nẵng - Công ty TNHH Vận Tải Du Lịch Hoàng Lân"
                src="https://maps.google.com/maps?q=H%C3%B2a%20Ti%E1%BA%BFn%2C%20H%C3%B2a%20Vang%2C%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=14&ie=UTF8&iwloc=&output=embed"
                width="100%"
                height="100%"
                style="border:0; display:block;"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>

          <!-- CỘT PHẢI: FANPAGE FACEBOOK NGOÀI TRANG CHỦ -->
          <div class="lg:col-span-5 bg-white border border-gray-200 rounded-xl overflow-hidden shadow-sm flex flex-col">
            <div class="px-4 py-3 border-b border-gray-100 flex items-center justify-between">
              <div class="flex items-center gap-2">
                <i class="fa-brands fa-facebook text-[#1877F2] text-base"></i>
                <h3 class="text-xs sm:text-sm font-bold text-[#0D2B52]">Fanpage Facebook Hoàng Lân</h3>
              </div>
              <span class="text-[11px] font-medium text-green-600 flex items-center gap-1">
                <span class="w-2 h-2 rounded-full bg-green-500"></span> Đang hoạt động
              </span>
            </div>

            <!-- Giao diện nhúng Fanpage chuẩn Facebook Page Plugin -->
            <div class="p-4 flex-1 flex flex-col justify-between bg-[#F0F2F5]/60">
              <div class="bg-white rounded-xl border border-gray-200 overflow-hidden shadow-sm">
                <!-- Ảnh bìa Fanpage -->
                <div class="relative h-28 bg-[#0D2B52] overflow-hidden">
                  <img
                    src="https://drive.google.com/thumbnail?id=1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs&sz=w800"
                    data-fallback="https://lh3.googleusercontent.com/d/1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs"
                    onerror="handleImgError(this, 'HOANG LAN FANPAGE')"
                    alt="Ảnh bìa Fanpage Hoàng Lân"
                    class="w-full h-full object-cover opacity-65"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/30 to-transparent"></div>
                  <div class="absolute bottom-2.5 left-3 right-3 flex items-end gap-2.5">
                    <img
                      src="https://drive.google.com/thumbnail?id=1t2hdWGH4CXohwIKw8HmEIFJyz_5WvCG1&sz=w200"
                      data-fallback="https://lh3.googleusercontent.com/d/1t2hdWGH4CXohwIKw8HmEIFJyz_5WvCG1"
                      onerror="handleImgError(this, 'HL')"
                      alt="Avatar Fanpage Hoàng Lân"
                      class="w-12 h-12 rounded-lg bg-white p-0.5 border-2 border-white object-contain shadow flex-shrink-0"
                    />
                    <div class="min-w-0 text-white">
                      <h4 class="text-xs sm:text-sm font-bold truncate leading-tight">Vận Tải Du Lịch Hoàng Lân – Đà Nẵng</h4>
                      <p class="text-[11px] text-gray-200">5.200+ người theo dõi • Cho thuê xe tự lái &amp; du lịch</p>
                    </div>
                  </div>
                </div>

                <!-- Bài viết mới nhất trên Fanpage -->
                <div class="p-3.5 space-y-2.5 text-xs text-gray-700">
                  <div class="flex items-start justify-between gap-2 pb-2.5 border-b border-gray-100">
                    <p class="leading-relaxed">
                      <strong>Hoàng Lân Travel</strong> luôn sẵn dàn xe tự lái Vios, Mazda 3, Xpander, Carnival, xe điện VinFast VF5 – VF7 &amp; xe có tài 4 – 29 chỗ giao nhanh tại sân bay Đà Nẵng. Gọi ngay <strong>0905.662.432</strong>!
                    </p>
                  </div>
                  <div class="flex items-center gap-2">
                    <a
                      href="https://www.facebook.com/search/top?q=C%C3%B4ng%20ty%20TNHH%20V%E1%BA%ADn%20T%E1%BA%A3i%20Du%20L%E1%BB%8Bch%20Ho%C3%A0ng%20L%C3%A2n"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="flex-1 inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-[#1877F2] hover:bg-[#145DBF] text-white font-semibold text-xs transition-colors"
                    >
                      <i class="fa-solid fa-thumbs-up"></i> Thích Fanpage
                    </a>
                    <a
                      href="https://zalo.me/0905662432"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="flex-1 inline-flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-[#0068FF] hover:bg-[#0052CC] text-white font-semibold text-xs transition-colors"
                    >
                      <i class="fa-solid fa-comment-dots"></i> Nhắn Zalo
                    </a>
                  </div>
                </div>
              </div>

              <div class="mt-3 text-[11px] text-gray-500 text-center">
                Theo dõi Fanpage để nhận ưu đãi giảm giá cuối tuần và lịch xe trống mỗi ngày.
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- ========================================================================
       [UX Builder: Footer Chuẩn Flatsome]
       ======================================================================== -->
  <footer class="bg-[#081C38] text-gray-300 pt-10 pb-20 md:pb-8">
    <div class="hl-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6 pb-8 border-b border-white/10">
        <!-- Cột 1: Thông tin công ty -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://drive.google.com/thumbnail?id=1t2hdWGH4CXohwIKw8HmEIFJyz_5WvCG1&sz=w300"
              data-fallback="https://lh3.googleusercontent.com/d/1t2hdWGH4CXohwIKw8HmEIFJyz_5WvCG1"
              onerror="handleImgError(this, 'HOANG LAN')"
              alt="Logo Hoàng Lân"
              class="h-11 w-auto bg-white rounded-md p-1 object-contain"
            />
            <div>
              <p class="text-sm font-bold text-white leading-tight">HOÀNG LÂN TRAVEL</p>
              <p class="text-[11px] text-[#FCD34D]">hoanglan.com</p>
            </div>
          </div>
          <p class="text-xs font-semibold text-white">CÔNG TY TNHH VẬN TẢI DU LỊCH HOÀNG LÂN</p>
          <ul class="space-y-1.5 text-xs text-gray-300">
            <li><i class="fa-solid fa-location-dot text-[#D68A12] w-4"></i> Địa chỉ: Hòa Tiến, Đà Nẵng</li>
            <li><i class="fa-solid fa-phone text-[#D68A12] w-4"></i> Hotline: <a href="tel:0905662432" class="text-white font-bold hover:text-[#FCD34D]">0905.662.432</a></li>
            <li><i class="fa-solid fa-globe text-[#D68A12] w-4"></i> Website: <a href="https://hoanglan.com" class="hover:text-[#FCD34D]">hoanglan.com</a></li>
            <li><i class="fa-solid fa-building text-[#D68A12] w-4"></i> MST: 0402310001</li>
          </ul>
        </div>

        <!-- Cột 2: Thuê xe tự lái -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-[#FCD34D] mb-3">Thuê xe tự lái</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#sec-4cho" onclick="scrollToCategory('sec-4cho', event)" class="hover:text-white transition-colors">Thuê xe 4 chỗ tự lái</a></li>
            <li><a href="#sec-5cho" onclick="scrollToCategory('sec-5cho', event)" class="hover:text-white transition-colors">Thuê xe 5 chỗ tự lái</a></li>
            <li><a href="#sec-7cho" onclick="scrollToCategory('sec-7cho', event)" class="hover:text-white transition-colors">Thuê xe 7 chỗ tự lái</a></li>
            <li><a href="#sec-xedien" onclick="scrollToCategory('sec-xedien', event)" class="hover:text-white transition-colors">Thuê xe điện VinFast</a></li>
            <li><a href="#filtered-results-bar" onclick="filterByTransmission(event)" class="hover:text-white transition-colors">Thuê xe số sàn / Số tự động</a></li>
          </ul>
        </div>

        <!-- Cột 3: Xe có tài & Dịch vụ -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-[#FCD34D] mb-3">Xe có tài &amp; Tuyến điểm</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#sec-cotai" onclick="scrollToCategory('sec-cotai', event)" class="hover:text-white transition-colors">Thuê xe 4 – 7 – 16 – 29 chỗ có tài</a></li>
            <li><a href="#sec-cotai" onclick="openProductById('ct-limousine', event)" class="hover:text-white transition-colors">Thuê xe Limousine cao cấp</a></li>
            <li><a href="#sec-dichvu" onclick="openProductById('dv-sanbay', event)" class="hover:text-white transition-colors">Đưa đón sân bay Đà Nẵng</a></li>
            <li><a href="#sec-dichvu" onclick="openProductById('dv-hoian', event)" class="hover:text-white transition-colors">Tour Hội An – Bà Nà – Huế</a></li>
            <li><a href="#sec-dichvu" onclick="openProductById('dv-theothang', event)" class="hover:text-white transition-colors">Thuê xe cưới hỏi &amp; Theo tháng</a></li>
          </ul>
        </div>

        <!-- Cột 4: Hỗ trợ khách hàng -->
        <div>
          <h4 class="text-xs font-bold uppercase tracking-wider text-[#FCD34D] mb-3">Hỗ trợ &amp; Chính sách</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#bang-gia" class="hover:text-white transition-colors">Bảng giá thuê xe Đà Nẵng</a></li>
            <li><a href="#bao-gia" class="hover:text-white transition-colors">Đăng ký nhận báo giá nhanh</a></li>
            <li><a href="#tin-tuc" class="hover:text-white transition-colors">Thủ tục thuê xe tự lái</a></li>
            <li><a href="#lien-he" class="hover:text-white transition-colors">Bản đồ &amp; Thông tin liên hệ</a></li>
          </ul>
        </div>
      </div>

      <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11.5px] text-gray-400">
        <p>&copy; 2026 CÔNG TY TNHH VẬN TẢI DU LỊCH HOÀNG LÂN (hoanglan.com). Bảo lưu mọi quyền.</p>
        <p>Thiết kế chuẩn giao diện Flatsome • Phục vụ 24/7 tại Đà Nẵng</p>
      </div>
    </div>
  </footer>

  <!-- ========================================================================
       CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (TƯƠNG THÍCH PC & MOBILE)
       ======================================================================== -->
  <div class="floating-contact-dock" aria-label="Liên hệ nhanh">
    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/search/top?q=C%C3%B4ng%20ty%20TNHH%20V%E1%BA%ADn%20T%E1%BA%A3i%20Du%20L%E1%BB%8Bch%20Ho%C3%A0ng%20L%C3%A2n"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Facebook Hoàng Lân"
      class="float-btn bg-[#1877F2]"
    >
      <span class="w-6 h-6 rounded-full bg-white/15 flex items-center justify-center flex-shrink-0">
        <i class="fa-brands fa-facebook-f text-sm"></i>
      </span>
      <span class="float-btn-label">Facebook</span>
    </a>

    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0905662432"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo 0905.662.432"
      class="float-btn bg-[#0068FF]"
    >
      <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center flex-shrink-0">
        Zalo
      </span>
      <span class="float-btn-label">Chat Zalo</span>
    </a>

    <!-- Nút Hotline -->
    <a
      href="tel:0905662432"
      aria-label="Gọi Hotline 0905.662.432"
      class="float-btn bg-[#DC2626] hotline-pulse"
    >
      <span class="w-6 h-6 rounded-full bg-white/20 flex items-center justify-center flex-shrink-0">
        <i class="fa-solid fa-phone-volume text-sm"></i>
      </span>
      <span class="float-btn-label">0905.662.432</span>
    </a>
  </div>

  <!-- ========================================================================
       GIỎ ĐẶT XE (CART DRAWER)
       ======================================================================== -->
  <div id="cartOverlay" class="fixed inset-0 bg-black/50 z-[95] hidden" onclick="toggleCartDrawer(false)"></div>
  <aside
    id="cartDrawer"
    class="fixed top-0 right-0 bottom-0 w-[90%] max-w-[380px] bg-white z-[100] transform translate-x-full transition-transform duration-300 flex flex-col shadow-2xl"
    aria-label="Giỏ đặt xe"
  >
    <div class="px-4 py-3.5 bg-[#0D2B52] text-white flex items-center justify-between">
      <div class="flex items-center gap-2">
        <i class="fa-solid fa-bag-shopping text-[#FCD34D]"></i>
        <h3 class="text-sm font-bold uppercase">Giỏ đặt xe của bạn</h3>
      </div>
      <button type="button" onclick="toggleCartDrawer(false)" aria-label="Đóng giỏ hàng" class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
    </div>

    <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

    <div class="p-4 border-t border-gray-200 bg-[#F7F8FA] space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="text-gray-600 font-medium">Tạm tính:</span>
        <span id="cartTotalPrice" class="text-base font-extrabold text-[#C81E1E]">0đ</span>
      </div>
      <button
        type="button"
        onclick="checkoutFromCart()"
        class="w-full py-2.5 rounded-lg bg-[#D68A12] hover:bg-[#B8730A] text-white font-bold text-sm transition-colors"
      >
        Xác nhận &amp; Gửi yêu cầu đặt xe
      </button>
    </div>
  </aside>

  <!-- ========================================================================
       MODAL XEM CHI TIẾT SẢN PHẨM (QUICK VIEW CHUẨN FLATSOME)
       ======================================================================== -->
  <div id="productModal" class="fixed inset-0 bg-black/60 z-[110] hidden items-center justify-center p-3 sm:p-4" onclick="closeProductModal(event)">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[92vh] overflow-y-auto shadow-2xl relative" onclick="event.stopPropagation()">
      <button
        type="button"
        onclick="closeProductModal()"
        aria-label="Đóng"
        class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-white/90 hover:bg-gray-100 text-gray-700 border border-gray-200 flex items-center justify-center"
      >
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="productModalBody" class="grid grid-cols-1 sm:grid-cols-2 gap-4 p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- ========================================================================
       MODAL ĐỌC BÀI VIẾT TIN TỨC
       ======================================================================== -->
  <div id="articleModal" class="fixed inset-0 bg-black/60 z-[110] hidden items-center justify-center p-3 sm:p-4" onclick="closeArticleModal(event)">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative p-5 sm:p-6" onclick="event.stopPropagation()">
      <button
        type="button"
        onclick="closeArticleModal()"
        aria-label="Đóng bài viết"
        class="absolute top-3 right-3 w-8 h-8 rounded-full bg-gray-100 hover:bg-gray-200 text-gray-700 flex items-center justify-center"
      >
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="articleModalContent"></div>
    </div>
  </div>

  <!-- THÔNG BÁO TOAST GỌN NHẸ (KHÔNG DÙNG ALERT) -->
  <div
    id="toastBox"
    class="fixed bottom-20 left-1/2 -translate-x-1/2 z-[120] hidden bg-[#0D2B52] text-white text-xs sm:text-sm font-medium px-4 py-2.5 rounded-full shadow-xl border border-white/15 whitespace-nowrap"
  ></div>

  <!-- ========================================================================
       JAVASCRIPT ĐIỀU KHIỂN DỮ LIỆU XE, BANNER 3S, TÌM KIẾM, GIỎ HÀNG & FORM
       ======================================================================== -->
  <script>
    /**
     * Hàm tạo đường dẫn ảnh Google Drive tối ưu và ổn định kèm ảnh dự phòng
     */
    function driveImg(fileId, width = 900) {
      return `https://drive.google.com/thumbnail?id=${fileId}&sz=w${width}`;
    }

    function driveFallback(fileId) {
      return `https://lh3.googleusercontent.com/d/${fileId}`;
    }

    /**
     * Xử lý ảnh dự phòng 2 lớp nếu kết nối Google Drive bị chậm/chặn
     */
    function handleImgError(imgEl, label) {
      if (!imgEl.dataset.triedFallback && imgEl.dataset.fallback) {
        imgEl.dataset.triedFallback = '1';
        imgEl.src = imgEl.dataset.fallback;
      } else {
        imgEl.onerror = null;
        imgEl.src = `https://placehold.co/600x450/0D2B52/FFFFFF?text=${encodeURIComponent(label || 'HOANG LAN')}`;
      }
    }

    /**
     * Định dạng tiền tệ VNĐ
     */
    function formatVND(amount) {
      return amount.toLocaleString('vi-VN') + 'đ';
    }

    /**
     * Tính phần trăm giảm giá chuẩn Flatsome
     */
    function calcDiscount(original, sale) {
      if (!original || original <= sale) return 0;
      return Math.round(((original - sale) / original) * 100);
    }

    /* ========================================================================
       DANH SÁCH TOÀN BỘ XE & DỊCH VỤ (ĐÚNG TÊN & ĐÚNG LINK ẢNH GOOGLE DRIVE)
       ======================================================================== */
    const PRODUCTS = [
      // --- THUÊ XE 4 CHỖ TỰ LÁI ---
      {
        id: '4c-vios',
        name: 'XE VIOS 2021 AT',
        category: '4cho',
        group: 'tu-lai',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        originalPrice: 750000,
        salePrice: 650000,
        unit: '/ngày',
        transmission: 'Số tự động (Có bản Số sàn)',
        seats: '4 - 5 chỗ',
        fuel: 'Xăng tiết kiệm',
        desc: 'Toyota Vios 2021 AT bền bỉ, điều hòa mát sâu, cốp rộng, cực kỳ tiết kiệm nhiên liệu cho hành trình Đà Nẵng – Hội An – Huế.'
      },
      {
        id: '4c-cerato',
        name: 'XE KIA CERATO 2020 AT',
        category: '4cho',
        group: 'tu-lai',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        driveId: '1pbsP_PiarV5TVkY5trlnJiRyFkIX3h1Y',
        originalPrice: 900000,
        salePrice: 750000,
        unit: '/ngày',
        transmission: 'Số tự động AT',
        seats: '4 - 5 chỗ',
        fuel: 'Xăng',
        desc: 'Kia Cerato 2020 AT thiết kế thể thao trẻ trung, nội thất rộng rãi hàng đầu phân khúc C, vận hành êm ái.'
      },
      {
        id: '4c-mazda3',
        name: 'XE MAZDA 3 2019',
        category: '4cho',
        group: 'tu-lai',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        driveId: '1MzMUewugbWgtpIxC9Q1ihW94fOtSRNng',
        originalPrice: 900000,
        salePrice: 750000,
        unit: '/ngày',
        transmission: 'Số tự động AT',
        seats: '4 - 5 chỗ',
        fuel: 'Xăng SkyActiv',
        desc: 'Mazda 3 2019 kiểu dáng KODO sang trọng, cảm giác lái đầm chắc, rất được khách du lịch và công tác ưa chuộng.'
      },
      {
        id: '4c-elantra',
        name: 'XE ELANTRA 2020 AT',
        category: '4cho',
        group: 'tu-lai',
        categoryLabel: 'Thuê xe 4 chỗ tự lái',
        driveId: '18DlmfqGnpFtG_ZERSSJP2MOlbikl77K3',
        originalPrice: 900000,
        salePrice: 750000,
        unit: '/ngày',
        transmission: 'Số tự động AT',
        seats: '4 - 5 chỗ',
        fuel: 'Xăng',
        desc: 'Hyundai Elantra 2020 AT hiện đại, nhiều tiện nghi giải trí, cách âm tốt, phù hợp đi gia đình và công việc.'
      },

      // --- THUÊ XE 5 CHỖ TỰ LÁI ---
      {
        id: '5c-peugeot3008',
        name: 'XE PEUGEOT 3008 2020',
        category: '5cho',
        group: 'tu-lai',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        driveId: '1Q6dkTG8q8Lnko3XUsP-bU3rPng6SpTLQ',
        originalPrice: 1350000,
        salePrice: 1150000,
        unit: '/ngày',
        transmission: 'Số tự động AT',
        seats: '5 chỗ SUV',
        fuel: 'Xăng Turbo',
        desc: 'Peugeot 3008 2020 phong cách châu Âu đẳng cấp, khoang lái i-Cockpit sang trọng, gầm cao thoáng đãng.'
      },
      {
        id: '5c-cx5',
        name: 'XE CX5 2021',
        category: '5cho',
        group: 'tu-lai',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        driveId: '1cK8uMNucSxTTQaeBliWThdlksb9C5o05',
        originalPrice: 1300000,
        salePrice: 1100000,
        unit: '/ngày',
        transmission: 'Số tự động AT',
        seats: '5 chỗ SUV',
        fuel: 'Xăng SkyActiv',
        desc: 'Mazda CX-5 2021 gầm cao mạnh mẽ, nội thất da cao cấp, phù hợp chinh phục đèo Hải Vân và đường trường.'
      },
      {
        id: '5c-cx3',
        name: 'XE MAZDA CX-3 2023',
        category: '5cho',
        group: 'tu-lai',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        driveId: '1-qLnSSZ4Obif_Cjs41p-En9J8fk1DbuQ',
        originalPrice: 1050000,
        salePrice: 900000,
        unit: '/ngày',
        transmission: 'Số tự động AT',
        seats: '5 chỗ Crossover',
        fuel: 'Xăng',
        desc: 'Mazda CX-3 2023 đời mới, nhỏ gọn linh hoạt trong phố Đà Nẵng nhưng vẫn đủ gầm cao cho mọi chuyến đi.'
      },
      {
        id: '5c-sonet',
        name: 'XE KIA SONET 2023',
        category: '5cho',
        group: 'tu-lai',
        categoryLabel: 'Thuê xe 5 chỗ tự lái',
        driveId: '13ZyiJM83qbzBT9mOwodmVC_AAUNxHgca',
        originalPrice: 950000,
        salePrice: 800000,
        unit: '/ngày',
        transmission: 'Số tự động AT',
        seats: '5 chỗ SUV đô thị',
        fuel: 'Xăng',
        desc: 'Kia Sonet 2023 gầm cao năng động, trang bị camera lùi, màn hình giải trí sắc nét, dễ lái và tiết kiệm xăng.'
      },

      // --- THUÊ XE 7 CHỖ TỰ LÁI ---
      {
        id: '7c-sedona',
        name: 'XE SEDONA 2019',
        category: '7cho',
        group: 'tu-lai',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        driveId: '1tnAypPlTJxDZwj0P5VNeWtZkyU6Xu9eO',
        originalPrice: 1500000,
        salePrice: 1300000,
        unit: '/ngày',
        transmission: 'Số tự động AT',
        seats: '7 chỗ MPV cỡ lớn',
        fuel: 'Dầu / Xăng',
        desc: 'Kia Sedona 2019 cửa lùa điện tiện lợi, không gian cực rộng rãi cho đại gia đình đi du lịch nhiều hành lý.'
      },
      {
        id: '7c-xpander',
        name: 'XE XPANDER 2022 AT',
        category: '7cho',
        group: 'tu-lai',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        driveId: '1PmmOfVbNBjzkqbVy5qDIDJy_EHn7Ow2B',
        originalPrice: 1050000,
        salePrice: 900000,
        unit: '/ngày',
        transmission: 'Số tự động (Có bản Số sàn)',
        seats: '7 chỗ MPV',
        fuel: 'Xăng tiết kiệm',
        desc: 'Mitsubishi Xpander 2022 AT mẫu xe 7 chỗ quốc dân, vận hành nhẹ nhàng, siêu tiết kiệm nhiên liệu.'
      },
      {
        id: '7c-carnival',
        name: 'XE CARNIVAL 2022',
        category: '7cho',
        group: 'tu-lai',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        driveId: '1N4y3HGZNtVvMJ1bvnQ7s-x6QiplFfC5T',
        originalPrice: 2200000,
        salePrice: 1850000,
        unit: '/ngày',
        transmission: 'Số tự động AT',
        seats: '7 chỗ VIP',
        fuel: 'Dầu cao cấp',
        desc: 'Kia Carnival 2022 SUV đô thị hạng sang, ghế thương gia êm ái, hoàn hảo cho chuyến nghỉ dưỡng và đón đối tác.'
      },
      {
        id: '7c-sorento',
        name: 'XE KIA SORENTO 2021',
        category: '7cho',
        group: 'tu-lai',
        categoryLabel: 'Thuê xe 7 chỗ tự lái',
        driveId: '1YeQwsXKH9qRmVim-4My7KwMqOKH_dCk1',
        originalPrice: 1450000,
        salePrice: 1250000,
        unit: '/ngày',
        transmission: 'Số tự động AT',
        seats: '7 chỗ SUV',
        fuel: 'Dầu / Xăng',
        desc: 'Kia Sorento 2021 thế hệ mới, nội thất tiện nghi ngập tràn công nghệ an toàn, di chuyển mượt mà mọi cung đường.'
      },

      // --- THUÊ XE ĐIỆN VINFAST ---
      {
        id: 'ev-vf5',
        name: 'Vinfast VF5',
        category: 'xedien',
        group: 'tu-lai',
        categoryLabel: 'Thuê xe điện VinFast',
        driveId: '1QIbzrSaK5R9g0pjxLS4ODh466ilpAyYX',
        originalPrice: 850000,
        salePrice: 700000,
        unit: '/ngày',
        transmission: 'Số tự động (Xe điện)',
        seats: '5 chỗ',
        fuel: 'Thuần điện êm ái',
        desc: 'VinFast VF5 nhỏ gọn, tăng tốc mượt mà, không mùi xăng, tiết kiệm tối đa chi phí di chuyển tại Đà Nẵng.'
      },
      {
        id: 'ev-vf6',
        name: 'Vinfast VF6',
        category: 'xedien',
        group: 'tu-lai',
        categoryLabel: 'Thuê xe điện VinFast',
        driveId: '1XJcAtgzDRNtcFhuFiBbc42Zcqf65HmMU',
        originalPrice: 1100000,
        salePrice: 950000,
        unit: '/ngày',
        transmission: 'Số tự động (Xe điện)',
        seats: '5 chỗ SUV',
        fuel: 'Thuần điện',
        desc: 'VinFast VF6 thiết kế Ý tinh tế, trợ lý ảo thông minh, trải nghiệm lái xanh hiện đại cho gia đình.'
      },
      {
        id: 'ev-vf7',
        name: 'Vinfast VF7',
        category: 'xedien',
        group: 'tu-lai',
        categoryLabel: 'Thuê xe điện VinFast',
        driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
        originalPrice: 1450000,
        salePrice: 1250000,
        unit: '/ngày',
        transmission: 'Số tự động (Xe điện)',
        seats: '5 chỗ SUV hạng C',
        fuel: 'Thuần điện',
        desc: 'VinFast VF7 ngoại thất cá tính đầy cuốn hút, vận hành mạnh mẽ, cách âm xuất sắc và trạm sạc phủ khắp miền Trung.'
      },

      // --- THUÊ XE CÓ TÀI XẾ ---
      {
        id: 'ct-4cho',
        name: 'Thuê xe 4 chỗ có tài',
        category: 'cotai',
        group: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        driveId: '1ScfkGZEfvkofHgw2faCRbAkRYPW4mIGq',
        originalPrice: 1100000,
        salePrice: 950000,
        unit: '/ngày',
        transmission: 'Kèm tài xế chuyên nghiệp',
        seats: '4 chỗ đời mới',
        fuel: 'Trọn gói nhiên liệu',
        desc: 'Dịch vụ xe 4 chỗ kèm tài xế lịch sự, am hiểu điểm ăn uống – tham quan Đà Nẵng, phục vụ công tác và du lịch.'
      },
      {
        id: 'ct-7cho',
        name: 'Thuê xe 7 chỗ có tài',
        category: 'cotai',
        group: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        driveId: '1xL1CMakh8_ojGMe1ALRkZAlotSNTEkD8',
        originalPrice: 1350000,
        salePrice: 1150000,
        unit: '/ngày',
        transmission: 'Kèm tài xế chuyên nghiệp',
        seats: '7 chỗ rộng rãi',
        fuel: 'Trọn gói nhiên liệu',
        desc: 'Xe 7 chỗ đời mới kèm tài xế kinh nghiệm, đón trả tận nơi đúng giờ cho nhóm bạn và gia đình 4 – 6 khách.'
      },
      {
        id: 'ct-16cho',
        name: 'Thuê xe 16 chỗ',
        category: 'cotai',
        group: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        driveId: '1_m6E9-mPBG0fC9p8GBYhEqcUB7X1m5KP',
        originalPrice: 1850000,
        salePrice: 1600000,
        unit: '/ngày',
        transmission: 'Kèm tài xế chuyên nghiệp',
        seats: '16 chỗ (Ford Transit / Solati)',
        fuel: 'Trọn gói theo lịch trình',
        desc: 'Xe du lịch 16 chỗ ghế ngả êm ái, điều hòa cực mát, khoang hành lý rộng cho đoàn khách du lịch, công ty.'
      },
      {
        id: 'ct-29cho',
        name: 'Thuê xe 29 chỗ',
        category: 'cotai',
        group: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        driveId: '1oSGMsYNQDx6es_sGUcQV41gmAyRBNp8A',
        originalPrice: 2900000,
        salePrice: 2500000,
        unit: '/ngày',
        transmission: 'Kèm tài xế chuyên nghiệp',
        seats: '29 chỗ (Thaco / Universe)',
        fuel: 'Trọn gói theo lịch trình',
        desc: 'Xe 29 chỗ bầu hơi êm ái, micro karaoke giải trí, hầm hành lý rộng, lý tưởng cho đoàn du lịch, hội nghị.'
      },
      {
        id: 'ct-limousine',
        name: 'Thuê xe Limousine cao cấp',
        category: 'cotai',
        group: 'co-tai',
        categoryLabel: 'Thuê xe có tài xế',
        driveId: '1tnW3k73HYwZY20JJuAXxEQSBAi0MPrcG',
        originalPrice: 3500000,
        salePrice: 2950000,
        unit: '/ngày',
        transmission: 'Kèm tài xế VIP',
        seats: '9 – 11 chỗ Limousine',
        fuel: 'Trọn gói cao cấp',
        desc: 'Xe DCar Limousine ghế massage hạng thương gia, cổng sạc USB, WiFi tốc độ cao, đón tiếp khách VIP đẳng cấp.'
      },

      // --- DỊCH VỤ & TUYẾN ĐIỂM ---
      {
        id: 'dv-sanbay',
        name: 'Đưa đón sân bay Đà Nẵng',
        category: 'dichvu',
        group: 'dich-vu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
        originalPrice: 300000,
        salePrice: 250000,
        unit: '/lượt',
        transmission: 'Đón tận sảnh đúng giờ',
        seats: 'Xe 4 – 7 – 16 chỗ',
        fuel: 'Giá trọn gói',
        desc: 'Đưa đón sân bay Quốc tế Đà Nẵng về trung tâm thành phố, biển Mỹ Khê, Hội An nhanh chóng, không chờ đợi.'
      },
      {
        id: 'dv-hoian',
        name: 'Thuê xe đi Hội An – Cù Lao Chàm',
        category: 'dichvu',
        group: 'dich-vu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1mBsnEo1GJ5sDzZf4REQjSofNLbQvFBuo',
        originalPrice: 650000,
        salePrice: 550000,
        unit: '/chuyến',
        transmission: '1 chiều / Khứ hồi trong ngày',
        seats: 'Xe 4 – 7 – 16 chỗ',
        fuel: 'Trọn gói xăng xe & tài xế',
        desc: 'Đưa đón tham quan phố cổ Hội An, rừng dừa Bảy Mẫu, cảng Cửa Đại đi Cù Lao Chàm chủ động thời gian.'
      },
      {
        id: 'dv-bana',
        name: 'Thuê xe đi Bà Nà Hills – Núi Thần Tài',
        category: 'dichvu',
        group: 'dich-vu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        originalPrice: 750000,
        salePrice: 650000,
        unit: '/chuyến',
        transmission: 'Khứ hồi chờ đón tận nơi',
        seats: 'Xe 4 – 7 – 16 – 29 chỗ',
        fuel: 'Trọn gói không phát sinh',
        desc: 'Đưa đón trọn gói tham quan Cầu Vàng Bà Nà Hills và công viên suối khoáng nóng Núi Thần Tài an toàn, thoải mái.'
      },
      {
        id: 'dv-hue',
        name: 'Thuê xe đi Huế – Lăng Cô',
        category: 'dichvu',
        group: 'dich-vu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1YCHMVQdFaqDyAZJUWhqXfW_c5vl-7Umy',
        originalPrice: 1500000,
        salePrice: 1250000,
        unit: '/chuyến',
        transmission: 'Đi trong ngày / Qua đêm',
        seats: 'Xe 4 – 7 – 16 chỗ',
        fuel: 'Trọn gói phí cầu đường',
        desc: 'Hành trình khám phá Đèo Hải Vân, Vịnh Lăng Cô, Đầm Lập An và Kinh thành Huế với tài xế am hiểu cung đường.'
      },
      {
        id: 'dv-cuoihoi',
        name: 'Thuê xe cưới hỏi / Sự kiện',
        category: 'dichvu',
        group: 'dich-vu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1A-Gm6OCi-GjeytqOd3iiNXnswv2sbJkb',
        originalPrice: 1800000,
        salePrice: 1500000,
        unit: '/gói',
        transmission: 'Xe hoa + Xe đưa đón họ',
        seats: '4 chỗ – 29 chỗ đời mới',
        fuel: 'Hỗ trợ trang trí hoa xe',
        desc: 'Cung cấp xe hoa rước dâu sang trọng và đoàn xe 7 – 16 – 29 chỗ đưa đón hai họ chỉn chu, đúng giờ lành.'
      },
      {
        id: 'dv-theothang',
        name: 'Thuê xe theo tháng',
        category: 'dichvu',
        group: 'dich-vu',
        categoryLabel: 'Dịch vụ & Tuyến điểm',
        driveId: '1y0rm3UBjqL_tj0WI89aBOHoZBh_wd9Xy',
        originalPrice: 18000000,
        salePrice: 15000000,
        unit: '/tháng',
        transmission: 'Tự lái hoặc Có tài xế',
        seats: 'Đa dạng 4 – 7 – 16 chỗ',
        fuel: 'Xuất hóa đơn VAT đầy đủ',
        desc: 'Gói thuê xe hợp đồng tháng linh hoạt cho doanh nghiệp, chuyên gia, dự án tại Đà Nẵng với chi phí tối ưu nhất.'
      }
    ];

    /* ========================================================================
       DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC)
       ======================================================================== */
    const ARTICLES = [
      {
        id: 'art-1',
        title: 'Kinh nghiệm thuê xe tự lái Đà Nẵng tiết kiệm & thủ tục nhanh gọn',
        date: '15/12/2026',
        category: 'Cẩm nang thuê xe',
        driveId: '14xXWz49UgEWOwJxd43GLGcGEwrRh4BT0',
        excerpt: 'Cần chuẩn bị giấy tờ gì khi thuê xe tự lái tại Đà Nẵng? Kiểm tra xe trước khi nhận như thế nào để chuyến đi an tâm tuyệt đối?',
        content: `
          <p class="mb-3">Thuê xe tự lái tại Đà Nẵng giúp bạn hoàn toàn chủ động lịch trình khám phá biển Mỹ Khê, bán đảo Sơn Trà, Hội An hay đèo Hải Vân. Để nhận xe nhanh chóng trong 5 phút tại <strong>Hoàng Lân Travel</strong>, quý khách chỉ cần chuẩn bị:</p>
          <ul class="list-disc pl-5 space-y-1.5 mb-3">
            <li>Căn cước công dân gắn chip (hoặc VNeID định danh mức 2).</li>
            <li>Giấy phép lái xe ô tô hạng B1/B2 trở lên còn hiệu lực.</li>
            <li>Đặt cọc giữ xe linh hoạt theo thỏa thuận hợp đồng rõ ràng.</li>
          </ul>
          <p>Trước khi xuất phát, nhân viên của Hoàng Lân sẽ cùng quý khách kiểm tra ngoại thất, mức nhiên liệu và hướng dẫn các tính năng trên xe để chuyến đi an toàn, thoải mái nhất.</p>
        `
      },
      {
        id: 'art-2',
        title: 'Trải nghiệm thuê xe điện VinFast VF5, VF6, VF7 du lịch Đà Nẵng – Hội An',
        date: '10/12/2026',
        category: 'Xe điện VinFast',
        driveId: '1F-GGDtgVIccfjCh0VXP_K5JWsL2w6WVM',
        excerpt: 'Xu hướng di chuyển xanh bằng xe điện VinFast ngày càng được ưa chuộng nhờ vận hành êm ái, không mùi xăng và trạm sạc rộng khắp.',
        content: `
          <p class="mb-3">Hệ thống trạm sạc VinFast phủ dày đặc tại Đà Nẵng, Hội An và Huế giúp việc thuê xe điện tự lái trở nên cực kỳ tiện lợi.</p>
          <p class="mb-3">Dòng <strong>VinFast VF5</strong> phù hợp đi phố gọn nhẹ; trong khi <strong>VF6 và VF7</strong> mang lại không gian rộng rãi, khả năng tăng tốc mượt mà và độ cách âm vượt trội cho cả gia đình.</p>
          <p>Liên hệ ngay <strong>0905.662.432</strong> để đặt lịch xe điện VinFast với mức giá ưu đãi nhất trong tuần.</p>
        `
      },
      {
        id: 'art-3',
        title: 'Gợi ý lịch trình thuê xe đi Bà Nà Hills – Hội An – Huế trong 3 ngày',
        date: '05/12/2026',
        category: 'Tuyến điểm du lịch',
        driveId: '1FLQY6cEQNTEqy32RgJsAwLEr5A08sVe5',
        excerpt: 'Lên kế hoạch di chuyển hợp lý để khám phá trọn vẹn 3 điểm đến đẹp nhất miền Trung với chi phí thuê xe trọn gói cực kỳ hợp lý.',
        content: `
          <p class="mb-3">Nếu bạn có 3 ngày nghỉ tại Đà Nẵng, lịch trình sau sẽ giúp tối ưu thời gian di chuyển:</p>
          <ul class="list-disc pl-5 space-y-1.5 mb-3">
            <li><strong>Ngày 1:</strong> Đón sân bay Đà Nẵng – Bán đảo Sơn Trà – Chùa Linh Ứng – Phố cổ Hội An buổi tối.</li>
            <li><strong>Ngày 2:</strong> Khởi hành sớm đi Bà Nà Hills check-in Cầu Vàng – Làng Pháp, chiều về tắm biển Mỹ Khê.</li>
            <li><strong>Ngày 3:</strong> Vượt đèo Hải Vân – Vịnh Lăng Cô – Tham quan Đại Nội Huế và quay về sân bay.</li>
          </ul>
          <p>Hoàng Lân cung cấp đầy đủ xe tự lái và xe có tài xế 4 – 29 chỗ phục vụ trọn gói theo lịch trình riêng của đoàn.</p>
        `
      },
      {
        id: 'art-4',
        title: 'Lưu ý khi đặt xe đưa đón sân bay Đà Nẵng & xe hợp đồng theo tháng',
        date: '01/12/2026',
        category: 'Dịch vụ vận tải',
        driveId: '1SnBhKzZdwbnrtGXNhSKOnX9Ky9Br0NWs',
        excerpt: 'Đặt xe trước chuyến bay giúp tránh chờ đợi, báo giá trọn gói không lo tăng giá giờ cao điểm hay phát sinh phụ phí ngoài hợp đồng.',
        content: `
          <p class="mb-3">Khi đặt dịch vụ đưa đón sân bay Đà Nẵng tại <strong>CÔNG TY TNHH VẬN TẢI DU LỊCH HOÀNG LÂN</strong>, tài xế sẽ theo dõi mã chuyến bay của quý khách và có mặt trước tại sảnh đón.</p>
          <p>Đối với doanh nghiệp cần <strong>thuê xe theo tháng</strong> hoặc xe sự kiện, cưới hỏi, công ty hỗ trợ ký hợp đồng pháp nhân đầy đủ (MST: 0402310001) và xuất hóa đơn VAT nhanh chóng.</p>
        `
      }
    ];

    /* ========================================================================
       TRẠNG THÁI ỨNG DỤNG (GIỎ HÀNG & SLIDER)
       ======================================================================== */
    let cart = [];
    let currentSlide = 0;
    let bannerTimer = null;

    /**
     * Render 1 thẻ sản phẩm chuẩn Flatsome (chữ nhỏ gọn, % giảm giá góc trái trên)
     */
    function createProductCardHTML(item) {
      const discount = calcDiscount(item.originalPrice, item.salePrice);
      return `
        <article class="flatsome-product-card">
          <div class="flatsome-product-thumb" onclick="openProductModal('${item.id}')">
            ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
            <img
              src="${driveImg(item.driveId, 800)}"
              data-fallback="${driveFallback(item.driveId)}"
              onerror="handleImgError(this, '${item.name.replace(/'/g, '')}')"
              alt="${item.name}"
              loading="lazy"
            />
          </div>
          <div class="p-2.5 sm:p-3 flex-1 flex flex-col justify-between">
            <div>
              <h3 class="flatsome-product-title cursor-pointer" onclick="openProductModal('${item.id}')">
                ${item.name}
              </h3>
            </div>
            <div class="pt-1">
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 mb-2">
                <span class="text-[11px] sm:text-xs text-gray-400 line-through">${formatVND(item.originalPrice)}</span>
                <span class="text-[13px] sm:text-sm font-bold text-[#C81E1E]">${formatVND(item.salePrice)}<span class="text-[10.5px] font-medium text-gray-500">${item.unit}</span></span>
              </div>
              <div class="flex items-center gap-1.5">
                <button
                  type="button"
                  onclick="addToCart('${item.id}')"
                  class="flex-1 py-1.5 px-2 rounded-md bg-[#0D2B52] hover:bg-[#D68A12] text-white text-[11px] sm:text-xs font-semibold transition-colors whitespace-nowrap"
                >
                  Đặt xe
                </button>
                <button
                  type="button"
                  onclick="openProductModal('${item.id}')"
                  aria-label="Xem chi tiết ${item.name}"
                  class="py-1.5 px-2.5 rounded-md border border-gray-200 hover:border-[#0D2B52] text-[#0D2B52] text-[11px] sm:text-xs font-medium transition-colors"
                >
                  Chi tiết
                </button>
              </div>
            </div>
          </div>
        </article>
      `;
    }

    /**
     * Render toàn bộ danh mục sản phẩm và bài viết lên trang chủ
     */
    function renderHomepage() {
      const mapping = {
        '4cho': 'grid-4cho',
        '5cho': 'grid-5cho',
        '7cho': 'grid-7cho',
        'xedien': 'grid-xedien',
        'cotai': 'grid-cotai',
        'dichvu': 'grid-dichvu'
      };

      Object.keys(mapping).forEach(catKey => {
        const container = document.getElementById(mapping[catKey]);
        if (!container) return;
        const items = PRODUCTS.filter(p => p.category === catKey);
        container.innerHTML = items.map(createProductCardHTML).join('');
      });

      // Render Tin tức
      const blogGrid = document.getElementById('blogGrid');
      if (blogGrid) {
        blogGrid.innerHTML = ARTICLES.map(art => `
          <article class="bg-white border border-gray-200 rounded-xl overflow-hidden shadow-sm hover:shadow-md transition-shadow flex flex-col cursor-pointer" onclick="openArticleModal('${art.id}')">
            <div class="aspect-[16/10] bg-gray-100 overflow-hidden">
              <img
                src="${driveImg(art.driveId, 700)}"
                data-fallback="${driveFallback(art.driveId)}"
                onerror="handleImgError(this, 'TIN TUC')"
                alt="${art.title}"
                loading="lazy"
                class="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
              />
            </div>
            <div class="p-3.5 flex-1 flex flex-col justify-between">
              <div>
                <p class="text-[11px] font-semibold text-[#D68A12] mb-1">${art.category} • ${art.date}</p>
                <h3 class="text-xs sm:text-sm font-bold text-[#0D2B52] leading-snug mb-1.5 hover:text-[#D68A12] transition-colors">
                  ${art.title}
                </h3>
                <p class="text-xs text-gray-600 line-clamp-2">${art.excerpt}</p>
              </div>
              <span class="inline-flex items-center gap-1 text-xs font-semibold text-[#0D2B52] mt-3">
                Đọc tiếp <i class="fa-solid fa-arrow-right text-[10px]"></i>
              </span>
            </div>
          </article>
        `).join('');
      }
    }

    /* ========================================================================
       BANNER TỰ TRƯỢT 3 GIÂY
       ======================================================================== */
    function updateSlider() {
      const track = document.getElementById('heroSliderTrack');
      const dot0 = document.getElementById('bannerDot0');
      const dot1 = document.getElementById('bannerDot1');
      if (!track) return;

      track.style.transform = `translateX(-${currentSlide * 100}%)`;

      if (dot0 && dot1) {
        dot0.className = currentSlide === 0
          ? 'w-6 h-1.5 rounded-full bg-[#FCD34D] transition-all'
          : 'w-2.5 h-1.5 rounded-full bg-white/50 transition-all';
        dot1.className = currentSlide === 1
          ? 'w-6 h-1.5 rounded-full bg-[#FCD34D] transition-all'
          : 'w-2.5 h-1.5 rounded-full bg-white/50 transition-all';
      }
    }

    function moveSlide(step) {
      currentSlide = (currentSlide + step + 2) % 2;
      updateSlider();
      restartBannerAutoplay();
    }

    function goToSlide(index) {
      currentSlide = index;
      updateSlider();
      restartBannerAutoplay();
    }

    function restartBannerAutoplay() {
      if (bannerTimer) clearInterval(bannerTimer);
      bannerTimer = setInterval(() => {
        currentSlide = (currentSlide + 1) % 2;
        updateSlider();
      }, 3000); // Tự trượt sau mỗi 3 giây
    }

    /* ========================================================================
       TÌM KIẾM & LỌC DANH MỤC
       ======================================================================== */
    function scrollToCategory(sectionId, event) {
      if (event) event.preventDefault();
      document.getElementById('filtered-results-bar').classList.add('hidden');
      document.getElementById('homepageCatalogWrapper').classList.remove('hidden');
      const el = document.getElementById(sectionId);
      if (el) {
        el.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    }

    function resetCategoryFilter(event) {
      if (event) event.preventDefault();
      document.getElementById('headerSearchInput').value = '';
      document.getElementById('filtered-results-bar').classList.add('hidden');
      document.getElementById('homepageCatalogWrapper').classList.remove('hidden');
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function showFilteredProducts(items, title, subtitle) {
      const bar = document.getElementById('filtered-results-bar');
      const grid = document.getElementById('filteredGrid');
      const heading = document.getElementById('filteredHeading');
      const sub = document.getElementById('filteredSubtext');

      heading.textContent = title;
      sub.textContent = subtitle;

      if (items.length === 0) {
        grid.innerHTML = `
          <div class="col-span-full bg-white border border-gray-200 rounded-xl p-6 text-center">
            <p class="text-sm font-semibold text-[#0D2B52]">Không tìm thấy dòng xe phù hợp.</p>
            <p class="text-xs text-gray-500 mt-1">Quý khách vui lòng gọi trực tiếp 0905.662.432 để được hỗ trợ chọn xe theo yêu cầu.</p>
          </div>
        `;
      } else {
        grid.innerHTML = items.map(createProductCardHTML).join('');
      }

      document.getElementById('homepageCatalogWrapper').classList.add('hidden');
      bar.classList.remove('hidden');
      bar.scrollIntoView({ behavior: 'smooth', block: 'start' });
    }

    function filterByGroup(groupKey, label, event) {
      if (event) event.preventDefault();
      const items = PRODUCTS.filter(p => p.group === groupKey);
      showFilteredProducts(items, label, `Hiển thị ${items.length} dòng xe trong danh mục ${label}`);
    }

    function filterByTransmission(event) {
      if (event) event.preventDefault();
      const items = PRODUCTS.filter(p => p.group === 'tu-lai');
      showFilteredProducts(
        items,
        'Thuê xe số sàn / Số tự động',
        `Đầy đủ lựa chọn hộp số tự động (AT), số sàn (MT) và xe điện VinFast (${items.length} dòng xe)`
      );
    }

    function handleSearchSubmit(event) {
      event.preventDefault();
      const q = document.getElementById('headerSearchInput').value.trim().toLowerCase();
      if (!q) {
        resetCategoryFilter();
        return;
      }
      const matched = PRODUCTS.filter(p =>
        p.name.toLowerCase().includes(q) ||
        p.categoryLabel.toLowerCase().includes(q) ||
        p.transmission.toLowerCase().includes(q) ||
        p.desc.toLowerCase().includes(q)
      );
      showFilteredProducts(
        matched,
        `Kết quả tìm kiếm: "${q}"`,
        `Tìm thấy ${matched.length} sản phẩm / dịch vụ phù hợp`
      );
    }

    /* ========================================================================
       CHI TIẾT SẢN PHẨM (MODAL) & GIỎ ĐẶT XE
       ======================================================================== */
    function openProductById(productId, event) {
      if (event) event.preventDefault();
      openProductModal(productId);
    }

    function openProductModal(productId) {
      const item = PRODUCTS.find(p => p.id === productId);
      if (!item) return;
      const discount = calcDiscount(item.originalPrice, item.salePrice);

      const body = document.getElementById('productModalBody');
      body.innerHTML = `
        <div class="relative rounded-lg overflow-hidden bg-gray-100 aspect-[4/3] sm:aspect-auto sm:h-full">
          ${discount > 0 ? `<span class="flatsome-sale-badge">-${discount}%</span>` : ''}
          <img
            src="${driveImg(item.driveId, 1000)}"
            data-fallback="${driveFallback(item.driveId)}"
            onerror="handleImgError(this, '${item.name.replace(/'/g, '')}')"
            alt="${item.name}"
            class="w-full h-full object-cover"
          />
        </div>
        <div class="flex flex-col justify-between space-y-3">
          <div>
            <p class="text-[11px] font-bold uppercase text-[#D68A12]">${item.categoryLabel}</p>
            <h3 class="text-base sm:text-lg font-extrabold text-[#0D2B52] mt-0.5">${item.name}</h3>
            <div class="flex items-baseline gap-2 mt-2">
              <span class="text-xs sm:text-sm text-gray-400 line-through">${formatVND(item.originalPrice)}</span>
              <span class="text-lg sm:text-xl font-extrabold text-[#C81E1E]">${formatVND(item.salePrice)}<span class="text-xs font-medium text-gray-500">${item.unit}</span></span>
            </div>
            <p class="text-xs sm:text-sm text-gray-600 mt-2.5 leading-relaxed">${item.desc}</p>
            <div class="mt-3 pt-3 border-t border-gray-100 space-y-1.5 text-xs text-gray-700">
              <p><i class="fa-solid fa-users text-[#D68A12] w-4"></i> <strong>Quy cách:</strong> ${item.seats}</p>
              <p><i class="fa-solid fa-gears text-[#D68A12] w-4"></i> <strong>Vận hành:</strong> ${item.transmission}</p>
              <p><i class="fa-solid fa-gas-pump text-[#D68A12] w-4"></i> <strong>Nhiên liệu:</strong> ${item.fuel}</p>
              <p><i class="fa-solid fa-location-dot text-[#D68A12] w-4"></i> <strong>Giao nhận:</strong> Hòa Tiến, sân bay &amp; nội thành Đà Nẵng</p>
            </div>
          </div>
          <div class="flex flex-col sm:flex-row gap-2 pt-2">
            <button
              type="button"
              onclick="addToCart('${item.id}'); closeProductModal();"
              class="flex-1 py-2.5 px-4 rounded-lg bg-[#0D2B52] hover:bg-[#D68A12] text-white text-xs sm:text-sm font-bold transition-colors"
            >
              <i class="fa-solid fa-bag-shopping mr-1"></i> Thêm vào giỏ đặt xe
            </button>
            <a
              href="tel:0905662432"
              class="py-2.5 px-4 rounded-lg bg-[#DC2626] hover:bg-[#B91C1C] text-white text-xs sm:text-sm font-bold text-center transition-colors"
            >
              <i class="fa-solid fa-phone mr-1"></i> 0905.662.432
            </a>
          </div>
        </div>
      `;

      const modal = document.getElementById('productModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeProductModal() {
      const modal = document.getElementById('productModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openArticleModal(articleId) {
      const art = ARTICLES.find(a => a.id === articleId);
      if (!art) return;
      document.getElementById('articleModalContent').innerHTML = `
        <p class="text-xs font-bold text-[#D68A12] uppercase">${art.category} • ${art.date}</p>
        <h3 class="text-base sm:text-xl font-extrabold text-[#0D2B52] mt-1 mb-3">${art.title}</h3>
        <img
          src="${driveImg(art.driveId, 900)}"
          data-fallback="${driveFallback(art.driveId)}"
          onerror="handleImgError(this, 'TIN TUC')"
          alt="${art.title}"
          class="w-full max-h-64 object-cover rounded-lg mb-4"
        />
        <div class="text-xs sm:text-sm text-gray-700 leading-relaxed">${art.content}</div>
        <div class="mt-5 pt-4 border-t border-gray-100 flex flex-wrap items-center justify-between gap-2">
          <span class="text-xs font-semibold text-[#0D2B52]">CÔNG TY TNHH VẬN TẢI DU LỊCH HOÀNG LÂN</span>
          <a href="#bao-gia" onclick="closeArticleModal()" class="px-4 py-2 rounded-lg bg-[#D68A12] text-white text-xs font-bold">Nhận báo giá ngay</a>
        </div>
      `;
      const modal = document.getElementById('articleModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeArticleModal() {
      const modal = document.getElementById('articleModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    /* ========================================================================
       QUẢN LÝ GIỎ ĐẶT XE
       ======================================================================== */
    function addToCart(productId) {
      const product = PRODUCTS.find(p => p.id === productId);
      if (!product) return;
      const existing = cart.find(c => c.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...product, qty: 1 });
      }
      renderCart();
      showToast(`Đã thêm "${product.name}" vào giỏ đặt xe`);
    }

    function updateCartQty(productId, delta) {
      const idx = cart.findIndex(c => c.id === productId);
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) {
        cart.splice(idx, 1);
      }
      renderCart();
    }

    function renderCart() {
      const badge = document.getElementById('cartBadgeCount');
      const container = document.getElementById('cartItemsContainer');
      const totalEl = document.getElementById('cartTotalPrice');

      const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalMoney = cart.reduce((sum, item) => sum + item.salePrice * item.qty, 0);

      badge.textContent = totalQty;
      totalEl.textContent = formatVND(totalMoney);

      if (cart.length === 0) {
        container.innerHTML = `
          <div class="text-center py-10 text-gray-500">
            <i class="fa-solid fa-car-rear text-3xl text-gray-300 mb-2"></i>
            <p class="text-sm font-medium">Chưa có xe nào trong giỏ đặt.</p>
            <p class="text-xs mt-1">Hãy chọn dòng xe bạn cần để nhận báo giá nhanh!</p>
          </div>
        `;
        return;
      }

      container.innerHTML = cart.map(item => `
        <div class="flex gap-3 p-2.5 bg-white border border-gray-200 rounded-lg">
          <img
            src="${driveImg(item.driveId, 300)}"
            data-fallback="${driveFallback(item.driveId)}"
            onerror="handleImgError(this, 'XE')"
            alt="${item.name}"
            class="w-16 h-14 object-cover rounded flex-shrink-0"
          />
          <div class="flex-1 min-w-0">
            <p class="text-xs font-bold text-[#0D2B52] leading-snug">${item.name}</p>
            <p class="text-xs font-semibold text-[#C81E1E] mt-0.5">${formatVND(item.salePrice)} ${item.unit}</p>
            <div class="flex items-center gap-2 mt-1.5">
              <button type="button" onclick="updateCartQty('${item.id}', -1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">-</button>
              <span class="text-xs font-semibold">${item.qty}</span>
              <button type="button" onclick="updateCartQty('${item.id}', 1)" class="w-6 h-6 rounded border border-gray-300 text-xs font-bold hover:bg-gray-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function toggleCartDrawer(open) {
      const overlay = document.getElementById('cartOverlay');
      const drawer = document.getElementById('cartDrawer');
      if (open) {
        overlay.classList.remove('hidden');
        drawer.classList.remove('translate-x-full');
      } else {
        overlay.classList.add('hidden');
        drawer.classList.add('translate-x-full');
      }
    }

    function checkoutFromCart() {
      if (cart.length === 0) {
        showToast('Giỏ đặt xe đang trống, vui lòng chọn xe trước!');
        return;
      }
      const summary = cart.map(c => `${c.name} (x${c.qty})`).join(', ');
      document.getElementById('qNote').value = `Tôi muốn đặt xe: ${summary}`;
      toggleCartDrawer(false);
      document.getElementById('bao-gia').scrollIntoView({ behavior: 'smooth' });
      showToast('Đã điền danh sách xe vào form báo giá!');
    }

    /* ========================================================================
       MENU ĐIỆN THOẠI & FORM BÁO GIÁ
       ======================================================================== */
    function toggleMobileMenu(open) {
      const overlay = document.getElementById('mobileMenuOverlay');
      const drawer = document.getElementById('mobileMenuDrawer');
      if (open) {
        overlay.classList.remove('hidden');
        drawer.classList.remove('-translate-x-full');
      } else {
        overlay.classList.add('hidden');
        drawer.classList.add('-translate-x-full');
      }
    }

    function toggleSubAccordion(id) {
      const el = document.getElementById(id);
      if (el) el.classList.toggle('hidden');
    }

    function prefillQuote(serviceValue) {
      const select = document.getElementById('qService');
      if (select) {
        for (let i = 0; i < select.options.length; i++) {
          if (select.options[i].value === serviceValue) {
            select.selectedIndex = i;
            break;
          }
        }
      }
    }

    function handleQuoteSubmit(event) {
      event.preventDefault();
      const name = document.getElementById('qName').value.trim();
      const phone = document.getElementById('qPhone').value.trim();
      if (!name || !phone) return;

      const msg = document.getElementById('quoteSuccessMsg');
      msg.classList.remove('hidden');
      showToast('Đã gửi yêu cầu báo giá thành công!');
      event.target.reset();
    }

    let toastTimer = null;
    function showToast(text) {
      const toast = document.getElementById('toastBox');
      toast.textContent = text;
      toast.classList.remove('hidden');
      if (toastTimer) clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add('hidden');
      }, 2800);
    }

    /* ========================================================================
       KHỞI CHẠY KHI TRANG TẢI XONG
       ======================================================================== */
    window.addEventListener('DOMContentLoaded', () => {
      document.getElementById('mobileMenuOpenBtn').addEventListener('click', () => toggleMobileMenu(true));
      renderHomepage();
      renderCart();
      updateSlider();
      restartBannerAutoplay();
    });
  </script>
</body>
</html>

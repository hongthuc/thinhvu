<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>CÔNG TY TNHH MTV THỊNH VŨ | Thi Công Bảng Hiệu Quảng Cáo Đà Nẵng - thinhvu.com</title>
  <meta name="description" content="CÔNG TY TNHH MTV THỊNH VŨ (thinhvu.com) chuyên thiết kế, thi công bảng hiệu chữ nổi Mica, Inox, hộp đèn, đèn LED, mặt dựng Alu tại Đà Nẵng. Hotline: 0905.260.210." />

  <!-- Meta Thumbnail chia sẻ link trang web (Open Graph & Twitter Card sử dụng Logo Thịnh Vũ) -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="CÔNG TY TNHH MTV THỊNH VŨ - thinhvu.com" />
  <meta property="og:title" content="CÔNG TY TNHH MTV THỊNH VŨ | Thiết Kế & Thi Công Bảng Hiệu Quảng Cáo Đà Nẵng" />
  <meta property="og:description" content="Chuyên bảng hiệu chữ nổi Mica/Inox, hộp đèn, LED ma trận, Neon Sign, mặt dựng Alu chuyên nghiệp tại 26 Mạc Đỉnh Chi, Hải Châu, Đà Nẵng. Hotline: 0905.260.210" />
  <meta property="og:url" content="https://thinhvu.com" />
  <meta property="og:image" content="https://drive.google.com/thumbnail?id=1ZRWsvBE1hhcbaFpUp2oxWUH1aCYodhtI&sz=w1000" />
  <meta property="og:image:secure_url" content="https://drive.google.com/thumbnail?id=1ZRWsvBE1hhcbaFpUp2oxWUH1aCYodhtI&sz=w1000" />
  <meta property="og:image:alt" content="Logo Công Ty TNHH MTV Thịnh Vũ" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="CÔNG TY TNHH MTV THỊNH VŨ - thinhvu.com" />
  <meta name="twitter:description" content="Thi công bảng hiệu quảng cáo chuyên nghiệp tại Đà Nẵng - Hotline: 0905.260.210" />
  <meta name="twitter:image" content="https://drive.google.com/thumbnail?id=1ZRWsvBE1hhcbaFpUp2oxWUH1aCYodhtI&sz=w1000" />
  <link rel="icon" type="image/png" href="https://drive.google.com/thumbnail?id=1ZRWsvBE1hhcbaFpUp2oxWUH1aCYodhtI&sz=w256" />

  <!-- Google Font Inter hỗ trợ tiếng Việt sắc nét chuẩn Flatsome -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Font Awesome Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css" />

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
          },
          colors: {
            brand: {
              primary: '#0D3B66',    /* Xanh navy chủ đạo đồng bộ logo doanh nghiệp quảng cáo */
              dark: '#082542',
              light: '#1A548A',
              accent: '#D9820B',     /* Vàng đồng / Cam nhấn nổi bật */
              accentHover: '#B86B04',
              red: '#C81E1E',        /* Đỏ chuẩn badge giảm giá Flatsome */
              bg: '#F7F8FA',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Reset chuẩn đảm bảo hiển thị chính xác trên mọi trình duyệt và chống tràn viền ngang */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html, body {
      width: 100%;
      max-width: 100%;
      margin: 0;
      padding: 0;
      overflow-x: hidden;
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      color: #222222;
      background-color: #FFFFFF;
      scroll-behavior: smooth;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% kích thước màn hình máy tính */
    .tv-container {
      width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 12px;
      padding-right: 12px;
    }

    @media (min-width: 768px) {
      .tv-container {
        width: 98%;
        max-width: 1920px;
        padding-left: 10px;
        padding-right: 10px;
      }
    }

    /* Banner chuẩn kích thước: Mobile 300x250 (tỷ lệ 6:5), Desktop 1920x1000 (tỷ lệ 1.92:1) */
    .banner-viewport {
      position: relative;
      width: 100%;
      max-width: 300px;
      height: 250px;
      margin-left: auto;
      margin-right: auto;
      overflow: hidden;
      border-radius: 10px;
    }

    @media (min-width: 400px) and (max-width: 767px) {
      .banner-viewport {
        max-width: 100%;
        height: auto;
        aspect-ratio: 300 / 250;
      }
    }

    @media (min-width: 768px) {
      .banner-viewport {
        max-width: 1920px;
        width: 100%;
        height: auto;
        aspect-ratio: 1920 / 1000;
        border-radius: 12px;
      }
    }

    .banner-track {
      display: flex;
      width: 100%;
      height: 100%;
      transition: transform 0.65s cubic-bezier(0.25, 0.8, 0.25, 1);
    }

    .banner-slide {
      flex: 0 0 100%;
      width: 100%;
      height: 100%;
      position: relative;
      overflow: hidden;
    }

    /* Thanh tiêu đề danh mục chuẩn theme Flatsome */
    .flatsome-section-title {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #E5E7EB;
      margin-bottom: 18px;
      padding-bottom: 8px;
      gap: 10px;
    }

    .flatsome-section-title h2 {
      position: relative;
      font-size: 14px;
      font-weight: 700;
      text-transform: uppercase;
      color: #0D3B66;
      letter-spacing: 0.02em;
      margin: 0;
      line-height: 1.3;
    }

    @media (min-width: 768px) {
      .flatsome-section-title h2 {
        font-size: 16px;
      }
    }

    .flatsome-section-title h2::after {
      content: '';
      position: absolute;
      left: 0;
      bottom: -10px;
      width: 100%;
      min-width: 64px;
      height: 2px;
      background-color: #D9820B;
    }

    /* Card sản phẩm chuẩn Flatsome */
    .flatsome-product-card {
      background: #FFFFFF;
      border: 1px solid #ECEEF2;
      border-radius: 8px;
      overflow: hidden;
      transition: box-shadow 0.25s ease, transform 0.25s ease, border-color 0.25s ease;
      display: flex;
      flex-direction: column;
      height: 100%;
    }

    .flatsome-product-card:hover {
      box-shadow: 0 10px 24px rgba(13, 59, 102, 0.09);
      border-color: #D5DCE6;
      transform: translateY(-2px);
    }

    .flatsome-product-card .product-img-wrap {
      position: relative;
      width: 100%;
      aspect-ratio: 1 / 1;
      overflow: hidden;
      background-color: #F3F5F8;
    }

    .flatsome-product-card .product-img-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.4s ease;
      display: block;
    }

    .flatsome-product-card:hover .product-img-wrap img {
      transform: scale(1.06);
    }

    /* Badge % giảm giá góc trái bên trên chuẩn Flatsome */
    .flatsome-sale-badge {
      position: absolute;
      top: 8px;
      left: 8px;
      z-index: 10;
      width: 38px;
      height: 38px;
      border-radius: 9999px;
      background-color: #D9820B;
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 2px 6px rgba(0, 0, 0, 0.18);
      line-height: 1;
    }

    @media (min-width: 768px) {
      .flatsome-sale-badge {
        width: 42px;
        height: 42px;
        font-size: 12px;
      }
    }

    /* Dropdown Menu Desktop mượt mà */
    .nav-item-has-dropdown {
      position: relative;
    }

    .nav-dropdown {
      position: absolute;
      top: 100%;
      left: 0;
      min-width: 260px;
      background: #FFFFFF;
      border: 1px solid #E5E7EB;
      border-top: 3px solid #D9820B;
      border-radius: 0 0 8px 8px;
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.12);
      opacity: 0;
      visibility: hidden;
      transform: translateY(8px);
      transition: all 0.2s ease;
      z-index: 60;
      padding: 6px 0;
    }

    .nav-item-has-dropdown:hover .nav-dropdown {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    /* Hiệu ứng nhịp nhẹ cho cụm nút liên hệ nổi */
    @keyframes pulseRing {
      0% { transform: scale(1); opacity: 0.65; }
      100% { transform: scale(1.42); opacity: 0; }
    }

    .contact-pulse::before {
      content: '';
      position: absolute;
      inset: 0;
      border-radius: 9999px;
      background: inherit;
      z-index: -1;
      animation: pulseRing 2s infinite;
    }

    /* Ẩn thanh cuộn nhưng vẫn vuốt được cho danh mục nhanh trên mobile */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }

    /* Khoảng trống dưới cùng trên mobile để thanh liên hệ cố định không che nội dung footer */
    @media (max-width: 767px) {
      body {
        padding-bottom: 62px;
      }
    }
  </style>
</head>
<body class="bg-white text-slate-800">

  <!-- ==================== HEADER (2 HÀNG CHUẨN FLATSOME) ==================== -->
  <!-- Hàng trên: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (Không để nút gọi ngay tránh tràn viền) -->
  <!-- Hàng dưới: Danh mục chính 1 hàng liền mạch không xuống dòng tên danh mục -->
  <header class="sticky top-0 z-50 bg-white shadow-sm border-b border-slate-200 w-full">

    <!-- HÀNG TRÊN HEADER -->
    <div class="bg-white border-b border-slate-100">
      <div class="tv-container py-2 md:py-2.5 flex items-center justify-between gap-2 md:gap-6">

        <!-- Nút mở menu trên điện thoại -->
        <button id="mobileMenuBtn" type="button" aria-label="Mở danh mục" class="md:hidden p-2 rounded-lg text-brand-primary hover:bg-slate-100 transition shrink-0">
          <i class="fa-solid fa-bars text-xl"></i>
        </button>

        <!-- Logo chỉnh gọn nhỏ lại -->
        <a href="#trang-chu" class="flex items-center gap-2.5 shrink-0 group" title="CÔNG TY TNHH MTV THỊNH VŨ - thinhvu.com">
          <img
            src="https://drive.google.com/thumbnail?id=1ZRWsvBE1hhcbaFpUp2oxWUH1aCYodhtI&sz=w400"
            alt="Logo Công Ty TNHH MTV Thịnh Vũ"
            class="h-9 sm:h-10 md:h-11 w-auto max-w-[120px] md:max-w-[140px] object-contain rounded"
            onerror="if(!this.dataset.fb){this.dataset.fb='1';this.src='https://lh3.googleusercontent.com/d/1ZRWsvBE1hhcbaFpUp2oxWUH1aCYodhtI';}else{this.src='https://placehold.co/160x60/0D3B66/FFFFFF?text=THINH+VU';}"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-[12px] md:text-[13px] font-extrabold text-brand-primary tracking-tight">THỊNH VŨ</span>
            <span class="text-[10px] text-slate-500 font-medium">thinhvu.com</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm sản phẩm/dịch vụ (hàng trên) -->
        <div class="flex-1 max-w-xl relative">
          <form id="headerSearchForm" class="flex items-center w-full">
            <input
              id="searchInput"
              type="text"
              autocomplete="off"
              placeholder="Tìm bảng hiệu chữ nổi, hộp đèn, LED, Alu..."
              class="w-full h-9 md:h-10 pl-3.5 pr-10 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand-primary focus:bg-white transition"
            />
            <button type="submit" aria-label="Tìm kiếm" class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 md:w-8 md:h-8 rounded-full bg-brand-primary hover:bg-brand-light text-white flex items-center justify-center transition">
              <i class="fa-solid fa-magnifying-glass text-xs"></i>
            </button>
          </form>
          <!-- Kết quả gợi ý tìm kiếm nhanh -->
          <div id="searchResultsDropdown" class="hidden absolute left-0 right-0 top-full mt-1.5 bg-white border border-slate-200 rounded-xl shadow-xl z-50 max-h-80 overflow-y-auto"></div>
        </div>

        <!-- Nút Giỏ hàng (hàng trên) -->
        <button id="cartOpenBtn" type="button" class="relative flex items-center gap-2 px-2.5 py-2 md:px-3.5 md:py-2 rounded-full bg-slate-50 hover:bg-brand-primary hover:text-white border border-slate-200 text-brand-primary transition shrink-0 group">
          <i class="fa-solid fa-cart-shopping text-sm md:text-base"></i>
          <span class="hidden lg:inline text-xs font-semibold">Giỏ hàng</span>
          <span id="cartCountBadge" class="inline-flex items-center justify-center min-w-[20px] h-5 px-1 text-[11px] font-bold rounded-full bg-brand-accent text-white">0</span>
        </button>

      </div>
    </div>

    <!-- HÀNG DƯỚI HEADER: DANH MỤC TRANG WEB (Desktop 1 hàng gọn đẹp, không xuống dòng tên danh mục) -->
    <nav class="hidden md:block bg-brand-primary text-white w-full" aria-label="Danh mục chính">
      <div class="tv-container">
        <ul class="flex flex-wrap items-center justify-center gap-x-3 lg:gap-x-6 xl:gap-x-8 py-0 m-0 list-none">
          <li class="shrink-0">
            <a href="#trang-chu" class="block py-2.5 text-[11.5px] lg:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap text-white hover:text-amber-300 transition">
              TRANG CHỦ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#gioi-thieu" class="block py-2.5 text-[11.5px] lg:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap text-white hover:text-amber-300 transition">
              GIỚI THIỆU
            </a>
          </li>

          <!-- Dropdown Dịch vụ / Loại bảng hiệu -->
          <li class="nav-item-has-dropdown shrink-0">
            <a href="#dich-vu" class="flex items-center gap-1 py-2.5 text-[11.5px] lg:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap text-white hover:text-amber-300 transition">
              <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown text-slate-700">
              <a href="#cat-chu-noi" class="block px-4 py-2 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-primary transition whitespace-nowrap">Bảng hiệu chữ nổi</a>
              <a href="#cat-hop-den" class="block px-4 py-2 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-primary transition whitespace-nowrap">Bảng hiệu hộp đèn</a>
              <a href="#cat-den-led" class="block px-4 py-2 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-primary transition whitespace-nowrap">Bảng hiệu đèn LED &amp; Điện tử</a>
              <a href="#cat-mat-dung" class="block px-4 py-2 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-primary transition whitespace-nowrap">Mặt dựng &amp; Trang trí nội ngoại thất</a>
              <a href="#cat-nganh-nghe" class="block px-4 py-2 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-primary transition whitespace-nowrap">Dịch vụ theo ngành nghề</a>
            </div>
          </li>

          <!-- Dropdown Dự án đã làm -->
          <li class="nav-item-has-dropdown shrink-0">
            <a href="#du-an" class="flex items-center gap-1 py-2.5 text-[11.5px] lg:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap text-white hover:text-amber-300 transition">
              <span>DỰ ÁN ĐÃ LÀM</span>
              <i class="fa-solid fa-chevron-down text-[9px] opacity-80"></i>
            </a>
            <div class="nav-dropdown text-slate-700">
              <a href="#du-an" class="block px-4 py-2 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-primary transition whitespace-nowrap">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
              <a href="#du-an" class="block px-4 py-2 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-primary transition whitespace-nowrap">Hộp đèn / LED vẫy</a>
              <a href="#du-an" class="block px-4 py-2 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-primary transition whitespace-nowrap">Backdrop lễ tân / Văn phòng</a>
              <a href="#du-an" class="block px-4 py-2 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-primary transition whitespace-nowrap">Chữ nổi nghệ thuật / Neon Sign</a>
            </div>
          </li>

          <li class="shrink-0">
            <a href="#bang-gia" class="block py-2.5 text-[11.5px] lg:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap text-white hover:text-amber-300 transition">
              BẢNG GIÁ
            </a>
          </li>
          <li class="shrink-0">
            <a href="#tin-tuc" class="block py-2.5 text-[11.5px] lg:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap text-white hover:text-amber-300 transition">
              TIN TỨC
            </a>
          </li>
          <li class="shrink-0">
            <a href="#lien-he" class="block py-2.5 text-[11.5px] lg:text-[12.5px] font-semibold uppercase tracking-wide whitespace-nowrap text-white hover:text-amber-300 transition">
              LIÊN HỆ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- THANH DANH MỤC NHANH TRÊN ĐIỆN THOẠI (vuốt ngang mượt, không xuống dòng, không tràn trang) -->
    <div class="md:hidden bg-brand-primary text-white border-t border-white/10">
      <div class="flex items-center gap-1.5 overflow-x-auto no-scrollbar px-3 py-2">
        <a href="#trang-chu" class="shrink-0 px-2.5 py-1 rounded-full bg-white/15 text-[11px] font-semibold whitespace-nowrap">Trang chủ</a>
        <a href="#cat-chu-noi" class="shrink-0 px-2.5 py-1 rounded-full bg-white/10 text-[11px] font-semibold whitespace-nowrap">Chữ nổi</a>
        <a href="#cat-hop-den" class="shrink-0 px-2.5 py-1 rounded-full bg-white/10 text-[11px] font-semibold whitespace-nowrap">Hộp đèn</a>
        <a href="#cat-den-led" class="shrink-0 px-2.5 py-1 rounded-full bg-white/10 text-[11px] font-semibold whitespace-nowrap">LED &amp; Điện tử</a>
        <a href="#cat-mat-dung" class="shrink-0 px-2.5 py-1 rounded-full bg-white/10 text-[11px] font-semibold whitespace-nowrap">Mặt dựng Alu</a>
        <a href="#cat-nganh-nghe" class="shrink-0 px-2.5 py-1 rounded-full bg-white/10 text-[11px] font-semibold whitespace-nowrap">Theo ngành nghề</a>
        <a href="#du-an" class="shrink-0 px-2.5 py-1 rounded-full bg-white/10 text-[11px] font-semibold whitespace-nowrap">Dự án</a>
        <a href="#bang-gia" class="shrink-0 px-2.5 py-1 rounded-full bg-white/10 text-[11px] font-semibold whitespace-nowrap">Bảng giá</a>
        <a href="#tin-tuc" class="shrink-0 px-2.5 py-1 rounded-full bg-white/10 text-[11px] font-semibold whitespace-nowrap">Tin tức</a>
        <a href="#lien-he" class="shrink-0 px-2.5 py-1 rounded-full bg-white/10 text-[11px] font-semibold whitespace-nowrap">Liên hệ</a>
      </div>
    </div>
  </header>

  <!-- ==================== MOBILE MENU DRAWER ==================== -->
  <div id="mobileMenuOverlay" class="fixed inset-0 bg-black/50 z-50 hidden transition-opacity"></div>
  <aside id="mobileMenuDrawer" class="fixed top-0 left-0 bottom-0 w-[285px] max-w-[85vw] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-300 flex flex-col">
    <div class="p-4 bg-brand-primary text-white flex items-center justify-between">
      <div class="flex items-center gap-2.5">
        <img
          src="https://drive.google.com/thumbnail?id=1ZRWsvBE1hhcbaFpUp2oxWUH1aCYodhtI&sz=w200"
          alt="Logo Thịnh Vũ"
          class="h-8 w-auto rounded bg-white p-0.5 object-contain"
          onerror="this.src='https://placehold.co/80x40/FFFFFF/0D3B66?text=TV';"
        />
        <div class="leading-tight">
          <div class="text-xs font-bold">CÔNG TY THỊNH VŨ</div>
          <div class="text-[10px] text-amber-300">thinhvu.com</div>
        </div>
      </div>
      <button id="mobileMenuCloseBtn" type="button" aria-label="Đóng menu" class="p-1.5 rounded-lg hover:bg-white/15">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>
    </div>

    <div class="flex-1 overflow-y-auto divide-y divide-slate-100 text-sm">
      <a href="#trang-chu" class="mobile-nav-link block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">TRANG CHỦ</a>
      <a href="#gioi-thieu" class="mobile-nav-link block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">GIỚI THIỆU</a>

      <!-- Submenu Dịch vụ -->
      <div>
        <button type="button" class="mobile-accordion-btn w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
          <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-400 transition-transform"></i>
        </button>
        <div class="hidden bg-slate-50 px-4 py-1.5 space-y-1 text-[13px]">
          <a href="#cat-chu-noi" class="mobile-nav-link block py-1.5 text-slate-600 hover:text-brand-primary">• Bảng hiệu chữ nổi</a>
          <a href="#cat-hop-den" class="mobile-nav-link block py-1.5 text-slate-600 hover:text-brand-primary">• Bảng hiệu hộp đèn</a>
          <a href="#cat-den-led" class="mobile-nav-link block py-1.5 text-slate-600 hover:text-brand-primary">• Bảng hiệu đèn LED &amp; Điện tử</a>
          <a href="#cat-mat-dung" class="mobile-nav-link block py-1.5 text-slate-600 hover:text-brand-primary">• Mặt dựng &amp; Trang trí nội ngoại thất</a>
          <a href="#cat-nganh-nghe" class="mobile-nav-link block py-1.5 text-slate-600 hover:text-brand-primary">• Dịch vụ theo ngành nghề</a>
        </div>
      </div>

      <!-- Submenu Dự án -->
      <div>
        <button type="button" class="mobile-accordion-btn w-full flex items-center justify-between px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">
          <span>DỰ ÁN ĐÃ LÀM</span>
          <i class="fa-solid fa-chevron-down text-xs text-slate-400 transition-transform"></i>
        </button>
        <div class="hidden bg-slate-50 px-4 py-1.5 space-y-1 text-[13px]">
          <a href="#du-an" class="mobile-nav-link block py-1.5 text-slate-600 hover:text-brand-primary">• Bảng hiệu mặt tiền / Mặt dựng Alu</a>
          <a href="#du-an" class="mobile-nav-link block py-1.5 text-slate-600 hover:text-brand-primary">• Hộp đèn / LED vẫy</a>
          <a href="#du-an" class="mobile-nav-link block py-1.5 text-slate-600 hover:text-brand-primary">• Backdrop lễ tân / Văn phòng</a>
          <a href="#du-an" class="mobile-nav-link block py-1.5 text-slate-600 hover:text-brand-primary">• Chữ nổi nghệ thuật / Neon Sign</a>
        </div>
      </div>

      <a href="#bang-gia" class="mobile-nav-link block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">BẢNG GIÁ</a>
      <a href="#tin-tuc" class="mobile-nav-link block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">TIN TỨC</a>
      <a href="#lien-he" class="mobile-nav-link block px-4 py-3 font-semibold text-slate-800 hover:bg-slate-50">LIÊN HỆ</a>
    </div>

    <div class="p-4 border-t border-slate-100 bg-slate-50 text-xs text-slate-600 space-y-1">
      <div class="font-semibold text-brand-primary"><i class="fa-solid fa-phone mr-1.5"></i>0905.260.210</div>
      <div><i class="fa-solid fa-location-dot mr-1.5"></i>26 Mạc Đỉnh Chi, P. Hải Châu, TP Đà Nẵng</div>
    </div>
  </aside>

  <!-- ==================== NỘI DUNG CHÍNH ==================== -->
  <main id="trang-chu" class="w-full">

    <!-- ==================== 2 BANNER TỰ TRƯỢT 3 GIÂY (1920x1000 PC / 300x250 MOBILE) ==================== -->
    <section class="bg-slate-50 py-3 md:py-4 w-full">
      <div class="tv-container">
        <div id="heroBannerViewport" class="banner-viewport shadow-md bg-brand-dark select-none">
          <div id="heroBannerTrack" class="banner-track">

            <!-- BANNER 1 -->
            <div class="banner-slide">
              <!-- Ảnh nền công trình thực tế với lớp phủ tương phản cao giúp chữ nổi bật hoàn toàn -->
              <img
                src="https://drive.google.com/thumbnail?id=1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut&sz=w1600"
                alt="Thi công bảng hiệu chữ nổi chuyên nghiệp Thịnh Vũ"
                class="absolute inset-0 w-full h-full object-cover object-center"
                onerror="if(!this.dataset.fb){this.dataset.fb='1';this.src='https://lh3.googleusercontent.com/d/1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut';}else{this.src='https://placehold.co/1920x1000/0D3B66/FFFFFF?text=CONG+TY+THINH+VU';}"
              />
              <div class="absolute inset-0 bg-gradient-to-r from-[#071F3A]/92 via-[#0D3B66]/82 to-[#071F3A]/55"></div>

              <!-- Khung nội dung nằm hoàn toàn bên trong, cách xa viền banner ở cả Mobile (300x250) và PC (1920x1000) -->
              <div class="relative z-10 w-full h-full flex items-center justify-center md:justify-start px-7 py-6 sm:px-10 md:px-20 lg:px-28 xl:px-36">
                <div class="w-full max-w-[236px] sm:max-w-md md:max-w-2xl lg:max-w-3xl text-center md:text-left space-y-2 md:space-y-5">
                  <div class="text-[9px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-300">
                    CÔNG TY TNHH MTV THỊNH VŨ • ĐÀ NẴNG
                  </div>
                  <h1 class="text-[15px] sm:text-xl md:text-4xl lg:text-5xl xl:text-6xl font-extrabold text-white leading-tight drop-shadow">
                    THIẾT KẾ &amp; THI CÔNG<br />
                    <span class="text-amber-400">BẢNG HIỆU QUẢNG CÁO</span>
                  </h1>
                  <p class="text-[10.5px] sm:text-xs md:text-base lg:text-lg text-slate-100 leading-snug md:leading-relaxed max-w-xl mx-auto md:mx-0">
                    Chữ nổi Mica, Inox 304, Hộp đèn, Mặt dựng Alu &amp; LED ma trận. Xưởng sản xuất trực tiếp – Bảo hành tận tâm.
                  </p>
                  <div class="pt-1 md:pt-2 flex items-center justify-center md:justify-start gap-2 md:gap-4">
                    <a href="#form-bao-gia" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-full bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-[10px] sm:text-xs md:text-sm shadow-lg transition">
                      <span>NHẬN BÁO GIÁ NGAY</span>
                      <i class="fa-solid fa-arrow-right text-[9px] md:text-xs"></i>
                    </a>
                    <a href="#dich-vu" class="hidden sm:inline-flex items-center px-4 py-1.5 md:px-6 md:py-3 rounded-full bg-white/15 hover:bg-white/25 text-white border border-white/40 font-semibold text-xs md:text-sm backdrop-blur-sm transition">
                      Xem sản phẩm
                    </a>
                  </div>
                </div>
              </div>
            </div>

            <!-- BANNER 2 -->
            <div class="banner-slide">
              <img
                src="https://drive.google.com/thumbnail?id=1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN&sz=w1600"
                alt="Ốp mặt dựng Alu và bảng hiệu trọn gói Thịnh Vũ"
                class="absolute inset-0 w-full h-full object-cover object-center"
                onerror="if(!this.dataset.fb){this.dataset.fb='1';this.src='https://lh3.googleusercontent.com/d/1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN';}else{this.src='https://placehold.co/1920x1000/082542/FFFFFF?text=THINH+VU+QUANG+CAO';}"
              />
              <div class="absolute inset-0 bg-gradient-to-r from-[#082542]/92 via-[#0D3B66]/82 to-[#7A4500]/55"></div>

              <!-- Khung nội dung cách xa viền đều 4 phía, đảm bảo không mất chữ trên mọi màn hình -->
              <div class="relative z-10 w-full h-full flex items-center justify-center md:justify-start px-7 py-6 sm:px-10 md:px-20 lg:px-28 xl:px-36">
                <div class="w-full max-w-[236px] sm:max-w-md md:max-w-2xl lg:max-w-3xl text-center md:text-left space-y-2 md:space-y-5">
                  <div class="text-[9px] sm:text-xs md:text-sm font-bold uppercase tracking-widest text-amber-300">
                    KHẢO SÁT MIỄN PHÍ • THI CÔNG TRỌN GÓI
                  </div>
                  <h2 class="text-[15px] sm:text-xl md:text-4xl lg:text-5xl xl:text-6xl font-extrabold text-white leading-tight drop-shadow">
                    MẶT DỰNG ALU, NEON SIGN<br />
                    <span class="text-amber-400">NÂNG TẦM THƯƠNG HIỆU</span>
                  </h2>
                  <p class="text-[10.5px] sm:text-xs md:text-base lg:text-lg text-slate-100 leading-snug md:leading-relaxed max-w-xl mx-auto md:mx-0">
                    Giải pháp bảng hiệu trọn gói cho Spa, Quán Cafe, Shop thời trang, Showroom &amp; Văn phòng tại TP. Đà Nẵng.
                  </p>
                  <div class="pt-1 md:pt-2 flex items-center justify-center md:justify-start gap-2 md:gap-4">
                    <a href="tel:0905260210" class="inline-flex items-center gap-1.5 px-3.5 py-1.5 md:px-6 md:py-3 rounded-full bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-[10px] sm:text-xs md:text-sm shadow-lg transition">
                      <i class="fa-solid fa-phone text-[9px] md:text-xs"></i>
                      <span>HOTLINE: 0905.260.210</span>
                    </a>
                    <a href="#du-an" class="hidden sm:inline-flex items-center px-4 py-1.5 md:px-6 md:py-3 rounded-full bg-white/15 hover:bg-white/25 text-white border border-white/40 font-semibold text-xs md:text-sm backdrop-blur-sm transition">
                      Dự án đã làm
                    </a>
                  </div>
                </div>
              </div>
            </div>

          </div>

          <!-- Nút chuyển trái / phải -->
          <button id="bannerPrevBtn" type="button" aria-label="Banner trước" class="absolute left-1.5 md:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-brand-accent text-white flex items-center justify-center transition">
            <i class="fa-solid fa-chevron-left text-[10px] md:text-sm"></i>
          </button>
          <button id="bannerNextBtn" type="button" aria-label="Banner tiếp theo" class="absolute right-1.5 md:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 md:w-10 md:h-10 rounded-full bg-black/35 hover:bg-brand-accent text-white flex items-center justify-center transition">
            <i class="fa-solid fa-chevron-right text-[10px] md:text-sm"></i>
          </button>

          <!-- Chấm tròn chỉ báo slide -->
          <div class="absolute bottom-2 md:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
            <button type="button" data-slide="0" aria-label="Banner 1" class="banner-dot w-5 md:w-7 h-1.5 md:h-2 rounded-full bg-amber-400 transition-all"></button>
            <button type="button" data-slide="1" aria-label="Banner 2" class="banner-dot w-2 md:w-2.5 h-1.5 md:h-2 rounded-full bg-white/60 transition-all"></button>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== GIỚI THIỆU CÔNG TY (BỐ CỤC ĐƠN GIẢN CHUẨN UX BUILDER) ==================== -->
    <section id="gioi-thieu" class="py-7 md:py-10 bg-white border-b border-slate-100">
      <div class="tv-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-7 space-y-3">
            <div class="flatsome-section-title">
              <h2>GIỚI THIỆU CÔNG TY TNHH MTV THỊNH VŨ</h2>
            </div>
            <p class="text-sm text-slate-600 leading-relaxed">
              <strong>CÔNG TY TNHH MTV THỊNH VŨ</strong> (<span class="text-brand-primary font-semibold">thinhvu.com</span>) là đơn vị chuyên tư vấn, thiết kế, gia công và thi công trọn gói các hạng mục bảng hiệu quảng cáo, chữ nổi Mica – Inox, hộp đèn, đèn LED ma trận, Neon Sign và ốp mặt dựng Alu tại TP. Đà Nẵng và khu vực miền Trung.
            </p>
            <p class="text-sm text-slate-600 leading-relaxed">
              Với xưởng sản xuất trang bị máy cắt CNC, Laser hiện đại cùng đội ngũ kỹ thuật tay nghề cao, Thịnh Vũ cam kết mang đến sản phẩm sắc nét, bền đẹp theo thời gian, giá thành trực tiếp tại xưởng và tiến độ đúng hẹn.
            </p>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-3 pt-2">
              <div class="p-3 rounded-lg bg-slate-50 border border-slate-100 text-center">
                <i class="fa-solid fa-compass-drafting text-brand-accent text-lg mb-1"></i>
                <div class="text-xs font-bold text-brand-primary">Khảo sát miễn phí</div>
              </div>
              <div class="p-3 rounded-lg bg-slate-50 border border-slate-100 text-center">
                <i class="fa-solid fa-industry text-brand-accent text-lg mb-1"></i>
                <div class="text-xs font-bold text-brand-primary">Giá gốc tại xưởng</div>
              </div>
              <div class="p-3 rounded-lg bg-slate-50 border border-slate-100 text-center">
                <i class="fa-solid fa-clock text-brand-accent text-lg mb-1"></i>
                <div class="text-xs font-bold text-brand-primary">Đúng tiến độ</div>
              </div>
              <div class="p-3 rounded-lg bg-slate-50 border border-slate-100 text-center">
                <i class="fa-solid fa-shield-halved text-brand-accent text-lg mb-1"></i>
                <div class="text-xs font-bold text-brand-primary">Bảo hành dài hạn</div>
              </div>
            </div>
          </div>

          <div class="lg:col-span-5">
            <div class="rounded-xl overflow-hidden border border-slate-200 shadow-sm bg-slate-50">
              <img
                src="https://drive.google.com/thumbnail?id=1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY&sz=w1000"
                alt="Bảng hiệu công ty TNHH MTV Thịnh Vũ"
                class="w-full h-56 sm:h-64 object-cover"
                onerror="if(!this.dataset.fb){this.dataset.fb='1';this.src='https://lh3.googleusercontent.com/d/1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY';}else{this.src='https://placehold.co/800x500/0D3B66/FFFFFF?text=THINH+VU+DA+NANG';}"
              />
              <div class="p-3.5 bg-brand-primary text-white flex flex-wrap items-center justify-between gap-2 text-xs">
                <span><i class="fa-solid fa-location-dot text-amber-400 mr-1.5"></i>26 Mạc Đỉnh Chi, P. Hải Châu, Đà Nẵng</span>
                <a href="tel:0905260210" class="font-bold text-amber-300 hover:underline">0905.260.210</a>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== DỊCH VỤ / LOẠI BẢNG HIỆU (5 DANH MỤC CHUẨN FLATSOME) ==================== -->
    <section id="dich-vu" class="py-7 md:py-10 bg-brand-bg">
      <div class="tv-container space-y-10">

        <!-- 1. BẢNG HIỆU CHỮ NỔI -->
        <div id="cat-chu-noi" class="scroll-mt-28">
          <div class="flatsome-section-title">
            <h2>BẢNG HIỆU CHỮ NỔI</h2>
            <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">
              Tư vấn &amp; báo giá <i class="fa-solid fa-angle-right ml-0.5"></i>
            </a>
          </div>
          <div id="grid-chu-noi" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 md:gap-5"></div>
        </div>

        <!-- 2. BẢNG HIỆU HỘP ĐÈN -->
        <div id="cat-hop-den" class="scroll-mt-28">
          <div class="flatsome-section-title">
            <h2>BẢNG HIỆU HỘP ĐÈN</h2>
            <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">
              Tư vấn &amp; báo giá <i class="fa-solid fa-angle-right ml-0.5"></i>
            </a>
          </div>
          <div id="grid-hop-den" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 md:gap-5"></div>
        </div>

        <!-- 3. BẢNG HIỆU ĐÈN LED & ĐIỆN TỬ -->
        <div id="cat-den-led" class="scroll-mt-28">
          <div class="flatsome-section-title">
            <h2>BẢNG HIỆU ĐÈN LED &amp; ĐIỆN TỬ</h2>
            <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">
              Tư vấn &amp; báo giá <i class="fa-solid fa-angle-right ml-0.5"></i>
            </a>
          </div>
          <div id="grid-den-led" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-3 gap-3 md:gap-5"></div>
        </div>

        <!-- 4. MẶT DỰNG & TRANG TRÍ NỘI NGOẠI THẤT -->
        <div id="cat-mat-dung" class="scroll-mt-28">
          <div class="flatsome-section-title">
            <h2>MẶT DỰNG &amp; TRANG TRÍ NỘI NGOẠI THẤT</h2>
            <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">
              Tư vấn &amp; báo giá <i class="fa-solid fa-angle-right ml-0.5"></i>
            </a>
          </div>
          <div id="grid-mat-dung" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-3 gap-3 md:gap-5"></div>
        </div>

        <!-- 5. DỊCH VỤ THEO NGÀNH NGHỀ -->
        <div id="cat-nganh-nghe" class="scroll-mt-28">
          <div class="flatsome-section-title">
            <h2>DỊCH VỤ THEO NGÀNH NGHỀ</h2>
            <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">
              Tư vấn &amp; báo giá <i class="fa-solid fa-angle-right ml-0.5"></i>
            </a>
          </div>
          <div id="grid-nganh-nghe" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-3 md:gap-5"></div>
        </div>

      </div>
    </section>

    <!-- ==================== DỰ ÁN ĐÃ LÀM ==================== -->
    <section id="du-an" class="py-8 md:py-10 bg-white scroll-mt-28">
      <div class="tv-container">
        <div class="flatsome-section-title">
          <h2>DỰ ÁN ĐÃ LÀM</h2>
          <a href="#form-bao-gia" class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">
            Đặt thi công tương tự <i class="fa-solid fa-angle-right ml-0.5"></i>
          </a>
        </div>
        <div id="grid-du-an" class="grid grid-cols-2 sm:grid-cols-2 lg:grid-cols-4 gap-3 md:gap-5"></div>
      </div>
    </section>

    <!-- ==================== BẢNG GIÁ THAM KHẢO ==================== -->
    <section id="bang-gia" class="py-8 md:py-10 bg-brand-bg scroll-mt-28">
      <div class="tv-container">
        <div class="flatsome-section-title">
          <h2>BẢNG GIÁ THI CÔNG THAM KHẢO</h2>
          <span class="text-[11px] sm:text-xs text-slate-500">Đơn giá tại xưởng Đà Nẵng</span>
        </div>

        <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm">
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse text-xs sm:text-sm">
              <thead>
                <tr class="bg-brand-primary text-white">
                  <th class="py-3 px-4 font-semibold">Hạng mục thi công</th>
                  <th class="py-3 px-4 font-semibold">Quy cách / Chất liệu</th>
                  <th class="py-3 px-4 font-semibold text-right whitespace-nowrap">Đơn giá tham khảo</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-100">
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-800">Chữ nổi Mica (có đèn / không đèn)</td>
                  <td class="py-3 px-4 text-slate-600">Mica Đài Loan 2-3mm, hông uốn nổi, LED Hàn Quốc siêu sáng</td>
                  <td class="py-3 px-4 text-right font-bold text-brand-red whitespace-nowrap">950.000đ – 1.450.000đ/m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-800">Chữ nổi Inox 304 (vàng gương, trắng xước)</td>
                  <td class="py-3 px-4 text-slate-600">Inox 304 chống gỉ, cắt laser sắc nét, gắn LED hắt chân</td>
                  <td class="py-3 px-4 text-right font-bold text-brand-red whitespace-nowrap">2.800.000đ – 3.900.000đ/m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-800">Hộp đèn bạt Hiflex / Bạt 3M</td>
                  <td class="py-3 px-4 text-slate-600">Khung sắt mạ kẽm, viền nhôm V, đèn tuýp LED tiết kiệm điện</td>
                  <td class="py-3 px-4 text-right font-bold text-brand-red whitespace-nowrap">480.000đ – 950.000đ/m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-800">Hộp đèn Mica hút nổi &amp; Hộp đèn LED vẫy</td>
                  <td class="py-3 px-4 text-slate-600">Hút nổi 2 mặt in UV / dán decal, khung nhôm định hình bền bỉ</td>
                  <td class="py-3 px-4 text-right font-bold text-brand-red whitespace-nowrap">1.150.000đ – 2.200.000đ/cái</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-800">Ốp mặt dựng Alu (Aluminium)</td>
                  <td class="py-3 px-4 text-slate-600">Tấm Alu Alcorest/Trieuchen 3mm ngoài trời, khung sắt hộp</td>
                  <td class="py-3 px-4 text-right font-bold text-brand-red whitespace-nowrap">580.000đ – 850.000đ/m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-800">Biển LED ma trận &amp; Đèn Neon Sign LED</td>
                  <td class="py-3 px-4 text-slate-600">Module P10/P5 ngoài trời, điều khiển WiFi, Neon Flex 12V an toàn</td>
                  <td class="py-3 px-4 text-right font-bold text-brand-red whitespace-nowrap">Liên hệ đo thực tế</td>
                </tr>
              </tbody>
            </table>
          </div>
          <div class="px-4 py-3 bg-slate-50 border-t border-slate-100 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-600">
            <span>* Báo giá chính xác phụ thuộc vào kích thước, vị trí lắp đặt và vật liệu thực tế.</span>
            <a href="#form-bao-gia" class="font-bold text-brand-primary hover:text-brand-accent">Nhận báo giá chi tiết &rarr;</a>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== DANH MỤC CÁC BÀI VIẾT TRANG CHỦ (TIN TỨC) ==================== -->
    <section id="tin-tuc" class="py-8 md:py-10 bg-white scroll-mt-28">
      <div class="tv-container">
        <div class="flatsome-section-title">
          <h2>TIN TỨC &amp; KINH NGHIỆM LÀM BẢNG HIỆU</h2>
          <span class="text-[11px] sm:text-xs text-slate-500">Cập nhật mới nhất</span>
        </div>
        <div id="grid-tin-tuc" class="grid grid-cols-2 sm:grid-cols-2 lg:grid-cols-4 gap-3 md:gap-5"></div>
      </div>
    </section>

    <!-- ==================== FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ ==================== -->
    <section id="form-bao-gia" class="py-8 md:py-12 bg-brand-primary text-white scroll-mt-24">
      <div class="tv-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 md:gap-8 items-center">
          <div class="lg:col-span-5 space-y-4">
            <div class="text-xs font-bold uppercase tracking-widest text-amber-300">TƯ VẤN &amp; KHẢO SÁT MIỄN PHÍ</div>
            <h2 class="text-xl sm:text-2xl md:text-3xl font-extrabold leading-tight">
              GỬI YÊU CẦU NHẬN BÁO GIÁ NHANH TRONG 15 PHÚT
            </h2>
            <p class="text-sm text-slate-200 leading-relaxed">
              Để lại thông tin hạng mục bạn cần thi công, đội ngũ kỹ thuật <strong>CÔNG TY TNHH MTV THỊNH VŨ</strong> sẽ liên hệ tư vấn mẫu mã, lên phối cảnh 3D và báo giá tối ưu chi phí nhất.
            </p>
            <div class="space-y-2.5 pt-1 text-sm">
              <div class="flex items-center gap-3">
                <span class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center text-amber-400 shrink-0">
                  <i class="fa-solid fa-phone"></i>
                </span>
                <div>
                  <div class="text-xs text-slate-300">Hotline / Zalo tư vấn 24/7</div>
                  <a href="tel:0905260210" class="font-bold text-base text-white hover:text-amber-300">0905.260.210</a>
                </div>
              </div>
              <div class="flex items-center gap-3">
                <span class="w-8 h-8 rounded-full bg-white/10 flex items-center justify-center text-amber-400 shrink-0">
                  <i class="fa-solid fa-location-dot"></i>
                </span>
                <div>
                  <div class="text-xs text-slate-300">Địa chỉ văn phòng</div>
                  <div class="font-medium text-white">26 Mạc Đỉnh Chi, Phường Hải Châu, TP Đà Nẵng</div>
                </div>
              </div>
            </div>
          </div>

          <!-- Form Báo Giá -->
          <div class="lg:col-span-7">
            <form id="quoteRequestForm" class="bg-white text-slate-800 rounded-xl p-5 sm:p-6 shadow-xl space-y-4">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="qName" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                  <input id="qName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
                </div>
                <div>
                  <label for="qPhone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                  <input id="qPhone" type="tel" required placeholder="Ví dụ: 0905.xxx.xxx" class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="qService" class="block text-xs font-semibold text-slate-700 mb-1">Loại bảng hiệu quan tâm</label>
                  <select id="qService" class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-primary">
                    <option value="Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)">Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)</option>
                    <option value="Bảng hiệu hộp đèn (Hiflex / Mica hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Mica hút nổi / Siêu mỏng / LED vẫy)</option>
                    <option value="Bảng hiệu LED ma trận / Neon Sign / Màn hình LED">Bảng hiệu LED ma trận / Neon Sign / Màn hình LED</option>
                    <option value="Ốp mặt dựng Alu / Vách ngăn CNC / Tranh dán tường">Ốp mặt dựng Alu / Vách ngăn CNC / Tranh dán tường</option>
                    <option value="Thi công trọn gói Spa / Cafe / Shop / Công ty">Thi công trọn gói Spa / Cafe / Shop / Công ty</option>
                  </select>
                </div>
                <div>
                  <label for="qSize" class="block text-xs font-semibold text-slate-700 mb-1">Kích thước dự kiến (nếu có)</label>
                  <input id="qSize" type="text" placeholder="Ví dụ: Ngang 4m x Cao 1.2m" class="w-full h-10 px-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary" />
                </div>
              </div>

              <div>
                <label for="qNote" class="block text-xs font-semibold text-slate-700 mb-1">Nội dung yêu cầu chi tiết</label>
                <textarea id="qNote" rows="3" placeholder="Mô tả vị trí lắp đặt, yêu cầu thiết kế hoặc thời gian cần hoàn thành..." class="w-full p-3 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-primary"></textarea>
              </div>

              <button type="submit" class="w-full sm:w-auto px-7 py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-sm shadow transition flex items-center justify-center gap-2">
                <i class="fa-solid fa-paper-plane"></i>
                <span>GỬI YÊU CẦU BÁO GIÁ</span>
              </button>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== GOOGLE MAP & FANPAGE FACEBOOK NGOÀI TRANG CHỦ ==================== -->
    <section id="lien-he" class="py-8 md:py-10 bg-brand-bg scroll-mt-24">
      <div class="tv-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6">

          <!-- CỘT TRÁI: BẢN ĐỒ GOOGLE MAP (26 Mạc Đỉnh Chi, Phường Hải Châu, TP Đà Nẵng) -->
          <div class="lg:col-span-7 flex flex-col">
            <div class="flatsome-section-title">
              <h2>BẢN ĐỒ CHỈ ĐƯỜNG GOOGLE MAP</h2>
              <a href="https://maps.google.com/?q=26+M%E1%BA%A1c+%C4%90%E1%BB%89nh+Chi,+H%E1%BA%A3i+Ch%C3%A2u,+%C4%90%C3%A0+N%E1%BA%B5ng" target="_blank" rel="noopener noreferrer" class="text-[11px] sm:text-xs font-semibold text-brand-primary hover:text-brand-accent whitespace-nowrap">
                Mở Google Maps <i class="fa-solid fa-up-right-from-square ml-1 text-[10px]"></i>
              </a>
            </div>
            <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm flex-1 flex flex-col">
              <div class="w-full h-[300px] sm:h-[340px] bg-slate-100 relative">
                <iframe
                  title="Bản đồ Công Ty TNHH MTV Thịnh Vũ - 26 Mạc Đỉnh Chi, Hải Châu, Đà Nẵng"
                  src="https://maps.google.com/maps?q=26%20M%E1%BA%A1c%20%C4%90%E1%BB%89nh%20Chi,%20Ph%C6%B0%E1%BB%9Dng%20H%E1%BA%A3i%20Ch%C3%A2u,%20%C4%90%C3%A0%20N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                  class="w-full h-full border-0"
                  loading="lazy"
                  referrerpolicy="no-referrer-when-downgrade">
                </iframe>
              </div>
              <div class="p-3.5 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-600 bg-white border-t border-slate-100">
                <span><i class="fa-solid fa-map-pin text-brand-red mr-1.5"></i><strong>Địa chỉ:</strong> 26 Mạc Đỉnh Chi, Phường Hải Châu, TP Đà Nẵng</span>
                <span class="font-semibold text-brand-primary">MST: 0402298442</span>
              </div>
            </div>
          </div>

          <!-- CỘT PHẢI: FANPAGE FACEBOOK TRANG CHỦ -->
          <div class="lg:col-span-5 flex flex-col">
            <div class="flatsome-section-title">
              <h2>FANPAGE FACEBOOK CHÍNH THỨC</h2>
              <a href="https://www.facebook.com/search/top?q=C%C3%B4ng%20ty%20TNHH%20MTV%20Th%E1%BB%8Bnh%20V%C5%A9" target="_blank" rel="noopener noreferrer" class="text-[11px] sm:text-xs font-semibold text-[#1877F2] hover:underline whitespace-nowrap">
                Theo dõi <i class="fa-brands fa-facebook ml-1"></i>
              </a>
            </div>

            <!-- Card giao diện Fanpage Facebook chuyên nghiệp (luôn hiển thị đẹp trên mọi thiết bị & dễ gắn link Page Plugin trong Flatsome) -->
            <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm flex-1 flex flex-col">
              <!-- Ảnh bìa Fanpage -->
              <div class="relative h-36 bg-brand-dark overflow-hidden">
                <img
                  src="https://drive.google.com/thumbnail?id=1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc&sz=w800"
                  alt="Ảnh bìa Fanpage Công Ty TNHH MTV Thịnh Vũ"
                  class="w-full h-full object-cover opacity-75"
                  onerror="if(!this.dataset.fb){this.dataset.fb='1';this.src='https://lh3.googleusercontent.com/d/1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc';}else{this.src='https://placehold.co/600x240/0D3B66/FFFFFF?text=THINH+VU+FANPAGE';}"
                />
                <div class="absolute inset-0 bg-gradient-to-t from-black/80 via-black/30 to-transparent"></div>
                <div class="absolute bottom-3 left-3 right-3 flex items-end gap-3">
                  <img
                    src="https://drive.google.com/thumbnail?id=1ZRWsvBE1hhcbaFpUp2oxWUH1aCYodhtI&sz=w200"
                    alt="Avatar Fanpage Thịnh Vũ"
                    class="w-14 h-14 rounded-lg border-2 border-white bg-white object-contain p-1 shadow shrink-0"
                    onerror="this.src='https://placehold.co/100x100/FFFFFF/0D3B66?text=TV';"
                  />
                  <div class="text-white min-w-0">
                    <div class="font-bold text-sm truncate flex items-center gap-1.5">
                      <span>CÔNG TY TNHH MTV THỊNH VŨ</span>
                      <i class="fa-solid fa-circle-check text-[#1877F2] bg-white rounded-full text-xs"></i>
                    </div>
                    <div class="text-[11px] text-slate-200">Thi Công Bảng Hiệu Quảng Cáo Đà Nẵng</div>
                  </div>
                </div>
              </div>

              <!-- Thông tin & bài đăng nổi bật Fanpage -->
              <div class="p-4 flex-1 flex flex-col justify-between space-y-3">
                <div class="space-y-2.5 text-xs text-slate-600">
                  <div class="flex items-center justify-between text-[11px] text-slate-500 border-b border-slate-100 pb-2">
                    <span><i class="fa-solid fa-thumbs-up text-[#1877F2] mr-1"></i>Cập nhật công trình thực tế mỗi ngày</span>
                    <span class="font-semibold text-emerald-600">● Đang hoạt động</span>
                  </div>
                  <p class="leading-relaxed">
                    Theo dõi Fanpage <strong>Quảng Cáo Thịnh Vũ – thinhvu.com</strong> để xem hình ảnh thi công thực tế chữ nổi Mica, Inox, hộp đèn LED, mặt dựng Alu và nhận ưu đãi giảm giá đến 15%.
                  </p>
                  <div class="grid grid-cols-3 gap-2 pt-1">
                    <img src="https://drive.google.com/thumbnail?id=1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy&sz=w300" alt="Công trình 1" class="w-full h-16 object-cover rounded-md border border-slate-100" onerror="this.src='https://placehold.co/200x120/0D3B66/FFFFFF?text=Inox';" />
                    <img src="https://drive.google.com/thumbnail?id=1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z&sz=w300" alt="Công trình 2" class="w-full h-16 object-cover rounded-md border border-slate-100" onerror="this.src='https://placehold.co/200x120/0D3B66/FFFFFF?text=Neon';" />
                    <img src="https://drive.google.com/thumbnail?id=1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6&sz=w300" alt="Công trình 3" class="w-full h-16 object-cover rounded-md border border-slate-100" onerror="this.src='https://placehold.co/200x120/0D3B66/FFFFFF?text=Backdrop';" />
                  </div>
                </div>

                <div class="grid grid-cols-2 gap-2.5 pt-2">
                  <a href="https://www.facebook.com/search/top?q=C%C3%B4ng%20ty%20TNHH%20MTV%20Th%E1%BB%8Bnh%20V%C5%A9" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-[#1877F2] hover:bg-[#1465D1] text-white font-semibold text-xs transition">
                    <i class="fa-brands fa-facebook"></i>
                    <span>Thích Trang</span>
                  </a>
                  <a href="https://zalo.me/0905260210" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2 px-3 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-800 font-semibold text-xs transition">
                    <i class="fa-regular fa-comment-dots text-brand-primary"></i>
                    <span>Nhắn tin tư vấn</span>
                  </a>
                </div>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

  </main>

  <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
  <footer class="bg-brand-dark text-slate-300 pt-10 pb-6 border-t-4 border-brand-accent w-full">
    <div class="tv-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 pb-8 border-b border-white/10">

        <!-- Cột 1: Thông tin công ty -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://drive.google.com/thumbnail?id=1ZRWsvBE1hhcbaFpUp2oxWUH1aCYodhtI&sz=w300"
              alt="Logo Công Ty TNHH MTV Thịnh Vũ"
              class="h-10 w-auto bg-white rounded p-1 object-contain"
              onerror="this.src='https://placehold.co/120x50/FFFFFF/0D3B66?text=THINH+VU';"
            />
            <div>
              <div class="text-sm font-extrabold text-white">CÔNG TY TNHH MTV THỊNH VŨ</div>
              <div class="text-xs text-amber-400">Website: thinhvu.com</div>
            </div>
          </div>
          <p class="text-xs leading-relaxed text-slate-300">
            Đơn vị thiết kế, sản xuất và thi công bảng hiệu quảng cáo uy tín hàng đầu tại TP. Đà Nẵng. Cam kết thẩm mỹ, bền bỉ và tối ưu chi phí.
          </p>
          <ul class="space-y-1.5 text-xs">
            <li><i class="fa-solid fa-location-dot text-amber-400 w-4"></i> 26 Mạc Đỉnh Chi, P. Hải Châu, TP Đà Nẵng</li>
            <li><i class="fa-solid fa-phone text-amber-400 w-4"></i> <a href="tel:0905260210" class="text-white font-semibold hover:text-amber-300">0905.260.210</a></li>
            <li><i class="fa-solid fa-globe text-amber-400 w-4"></i> <a href="https://thinhvu.com" class="hover:text-amber-300">thinhvu.com</a></li>
            <li><i class="fa-solid fa-file-invoice text-amber-400 w-4"></i> MST: 0402298442</li>
          </ul>
        </div>

        <!-- Cột 2: Dịch vụ chính -->
        <div>
          <h3 class="text-xs font-bold uppercase tracking-wider text-white mb-3 pb-2 border-b border-white/15">DỊCH VỤ BẢNG HIỆU</h3>
          <ul class="space-y-2 text-xs">
            <li><a href="#cat-chu-noi" class="hover:text-amber-300 transition">Bảng hiệu chữ nổi Mica, Inox, Alu</a></li>
            <li><a href="#cat-hop-den" class="hover:text-amber-300 transition">Bảng hiệu hộp đèn Hiflex, Mica hút nổi</a></li>
            <li><a href="#cat-den-led" class="hover:text-amber-300 transition">Biển LED ma trận, Neon Sign, Màn hình LED</a></li>
            <li><a href="#cat-mat-dung" class="hover:text-amber-300 transition">Ốp mặt dựng Alu, Vách ngăn CNC</a></li>
            <li><a href="#cat-nganh-nghe" class="hover:text-amber-300 transition">Bảng hiệu Spa, Cafe, Shop, Công ty</a></li>
          </ul>
        </div>

        <!-- Cột 3: Danh mục trang -->
        <div>
          <h3 class="text-xs font-bold uppercase tracking-wider text-white mb-3 pb-2 border-b border-white/15">DANH MỤC TRANG WEB</h3>
          <ul class="space-y-2 text-xs">
            <li><a href="#trang-chu" class="hover:text-amber-300 transition">Trang chủ</a></li>
            <li><a href="#gioi-thieu" class="hover:text-amber-300 transition">Giới thiệu công ty</a></li>
            <li><a href="#du-an" class="hover:text-amber-300 transition">Dự án đã thi công</a></li>
            <li><a href="#bang-gia" class="hover:text-amber-300 transition">Bảng giá tham khảo</a></li>
            <li><a href="#tin-tuc" class="hover:text-amber-300 transition">Tin tức &amp; Tư vấn</a></li>
            <li><a href="#form-bao-gia" class="hover:text-amber-300 transition">Yêu cầu báo giá</a></li>
          </ul>
        </div>

        <!-- Cột 4: Giờ làm việc & Kết nối -->
        <div>
          <h3 class="text-xs font-bold uppercase tracking-wider text-white mb-3 pb-2 border-b border-white/15">HỖ TRỢ KHÁCH HÀNG</h3>
          <p class="text-xs text-slate-300 mb-3 leading-relaxed">
            Làm việc từ Thứ 2 – Thứ 7 (07:30 – 18:00). Hỗ trợ khảo sát &amp; tư vấn qua Zalo tất cả các ngày trong tuần.
          </p>
          <div class="flex items-center gap-2.5">
            <a href="tel:0905260210" aria-label="Gọi Hotline" class="w-9 h-9 rounded-full bg-brand-red hover:opacity-90 text-white flex items-center justify-center transition">
              <i class="fa-solid fa-phone text-sm"></i>
            </a>
            <a href="https://zalo.me/0905260210" target="_blank" rel="noopener noreferrer" aria-label="Chat Zalo" class="w-9 h-9 rounded-full bg-[#0068FF] hover:opacity-90 text-white flex items-center justify-center font-extrabold text-[11px] transition">
              Zalo
            </a>
            <a href="https://www.facebook.com/search/top?q=C%C3%B4ng%20ty%20TNHH%20MTV%20Th%E1%BB%8Bnh%20V%C5%A9" target="_blank" rel="noopener noreferrer" aria-label="Facebook Fanpage" class="w-9 h-9 rounded-full bg-[#1877F2] hover:opacity-90 text-white flex items-center justify-center transition">
              <i class="fa-brands fa-facebook-f text-sm"></i>
            </a>
          </div>
        </div>

      </div>

      <div class="pt-5 flex flex-col sm:flex-row items-center justify-between gap-2 text-[11.5px] text-slate-400">
        <div>&copy; 2026 <strong>CÔNG TY TNHH MTV THỊNH VŨ</strong> (thinhvu.com). Bản quyền thuộc về Thịnh Vũ.</div>
        <div>26 Mạc Đỉnh Chi, Phường Hải Châu, TP Đà Nẵng • Hotline: 0905.260.210</div>
      </div>
    </div>
  </footer>

  <!-- ==================== CỤM NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
  <!-- Phiên bản Máy Tính (Góc phải dưới, nổi bật rõ ràng) -->
  <div class="hidden md:flex fixed right-4 bottom-6 z-40 flex-col items-end gap-3">
    <!-- Zalo -->
    <a href="https://zalo.me/0905260210" target="_blank" rel="noopener noreferrer" class="group flex items-center gap-2.5 bg-[#0068FF] hover:bg-[#0055D4] text-white pl-3.5 pr-2 py-1.5 rounded-full shadow-lg transition">
      <span class="text-xs font-bold whitespace-nowrap">Chat Zalo</span>
      <span class="relative w-9 h-9 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center shadow contact-pulse">Zalo</span>
    </a>

    <!-- Facebook -->
    <a href="https://www.facebook.com/search/top?q=C%C3%B4ng%20ty%20TNHH%20MTV%20Th%E1%BB%8Bnh%20V%C5%A9" target="_blank" rel="noopener noreferrer" class="group flex items-center gap-2.5 bg-[#1877F2] hover:bg-[#1465D1] text-white pl-3.5 pr-2 py-1.5 rounded-full shadow-lg transition">
      <span class="text-xs font-bold whitespace-nowrap">Facebook</span>
      <span class="w-9 h-9 rounded-full bg-white text-[#1877F2] flex items-center justify-center shadow">
        <i class="fa-brands fa-facebook-f text-base"></i>
      </span>
    </a>

    <!-- Hotline -->
    <a href="tel:0905260210" class="group flex items-center gap-2.5 bg-[#D92027] hover:bg-[#B8181F] text-white pl-3.5 pr-2 py-1.5 rounded-full shadow-lg transition">
      <span class="text-xs font-bold whitespace-nowrap">0905.260.210</span>
      <span class="relative w-9 h-9 rounded-full bg-white text-[#D92027] flex items-center justify-center shadow contact-pulse">
        <i class="fa-solid fa-phone-volume text-sm"></i>
      </span>
    </a>
  </div>

  <!-- Phiên bản Điện Thoại (Thanh liên hệ cố định dưới đáy gọn gàng, 100% không tràn viền) -->
  <div class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 shadow-[0_-4px_14px_rgba(0,0,0,0.08)] px-2 py-2 grid grid-cols-3 gap-2">
    <a href="https://zalo.me/0905260210" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2 rounded-lg bg-[#0068FF] text-white font-bold text-xs shadow-sm active:scale-95 transition">
      <span class="font-extrabold text-[10px] px-1 py-0.5 rounded bg-white text-[#0068FF] leading-none">Zalo</span>
      <span>Zalo</span>
    </a>
    <a href="https://www.facebook.com/search/top?q=C%C3%B4ng%20ty%20TNHH%20MTV%20Th%E1%BB%8Bnh%20V%C5%A9" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2 rounded-lg bg-[#1877F2] text-white font-bold text-xs shadow-sm active:scale-95 transition">
      <i class="fa-brands fa-facebook-f text-xs"></i>
      <span>Facebook</span>
    </a>
    <a href="tel:0905260210" class="flex items-center justify-center gap-1.5 py-2 rounded-lg bg-[#D92027] text-white font-bold text-xs shadow-sm active:scale-95 transition">
      <i class="fa-solid fa-phone text-xs"></i>
      <span>Hotline</span>
    </a>
  </div>

  <!-- ==================== GIỎ HÀNG DRAWER ==================== -->
  <div id="cartOverlay" class="fixed inset-0 bg-black/50 z-50 hidden"></div>
  <aside id="cartDrawer" class="fixed top-0 right-0 bottom-0 w-[340px] max-w-[92vw] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-300 flex flex-col">
    <div class="p-4 bg-brand-primary text-white flex items-center justify-between">
      <div class="font-bold text-sm flex items-center gap-2">
        <i class="fa-solid fa-cart-shopping"></i>
        <span>GIỎ HÀNG YÊU CẦU (<span id="cartDrawerCount">0</span>)</span>
      </div>
      <button id="cartCloseBtn" type="button" aria-label="Đóng giỏ hàng" class="p-1.5 rounded-lg hover:bg-white/15">
        <i class="fa-solid fa-xmark text-lg"></i>
      </button>
    </div>

    <div id="cartItemsContainer" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-medium text-slate-600">Tạm tính tham khảo:</span>
        <span id="cartTotalAmount" class="font-extrabold text-brand-red text-base">0đ</span>
      </div>
      <button id="cartCheckoutBtn" type="button" class="w-full py-2.5 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-xs uppercase tracking-wide transition">
        Gửi đơn nhận báo giá chi tiết
      </button>
    </div>
  </aside>

  <!-- ==================== MODAL XEM CHI TIẾT SẢN PHẨM / BÀI VIẾT ==================== -->
  <div id="detailModal" class="fixed inset-0 bg-black/60 z-50 hidden items-center justify-center p-3 sm:p-5">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button id="detailModalClose" type="button" aria-label="Đóng" class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-slate-200 text-slate-700 flex items-center justify-center">
        <i class="fa-solid fa-xmark"></i>
      </button>
      <div id="detailModalBody" class="p-5 sm:p-6"></div>
    </div>
  </div>

  <!-- ==================== THÔNG BÁO TOAST (KHÔNG DÙNG ALERT) ==================== -->
  <div id="toastBox" class="fixed top-20 right-4 z-[70] hidden max-w-xs bg-brand-dark text-white text-xs sm:text-sm px-4 py-3 rounded-xl shadow-xl border-l-4 border-amber-400"></div>

  <!-- ==================== JAVASCRIPT DỮ LIỆU & TƯƠNG TÁC ==================== -->
  <script>
    // Hàm tạo URL ảnh từ Google Drive ID kèm ảnh dự phòng an toàn
    function driveImg(id) {
      return `https://drive.google.com/thumbnail?id=${id}&sz=w800`;
    }

    function driveFallbackAttr(id, label) {
      const safeLabel = encodeURIComponent(label.slice(0, 22));
      return `if(!this.dataset.fb){this.dataset.fb='1';this.src='https://lh3.googleusercontent.com/d/${id}';}else{this.src='https://placehold.co/600x600/0D3B66/FFFFFF?text=${safeLabel}';}`;
    }

    // Định dạng tiền tệ VNĐ
    function formatVND(num) {
      return num.toString().replace(/\B(?=(\d{3})+(?!\d))/g, '.') + '₫';
    }

    // Dữ liệu đầy đủ 18 sản phẩm dịch vụ (khớp chính xác tên & link ảnh Google Drive yêu cầu)
    const productsData = [
      // 1. Bảng hiệu chữ nổi
      {
        id: 'p1',
        group: 'chu-noi',
        categoryLabel: 'Chữ nổi Mica (có đèn / không đèn)',
        name: 'Chữ nổi mica vàng, viền inox vàng gương',
        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
        oldPrice: 1650000,
        salePrice: 1380000,
        unit: '/m²',
        discount: 16,
        desc: 'Mặt chữ sử dụng Mica vàng Đài Loan xuyên sáng cao cấp kết hợp viền uốn nổi Inox 304 vàng gương sáng bóng, tích hợp đèn LED Hàn Quốc siêu bền.'
      },
      {
        id: 'p2',
        group: 'chu-noi',
        categoryLabel: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
        name: 'Chữ nổi inox vàng đồng 304',
        driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
        oldPrice: 3600000,
        salePrice: 2990000,
        unit: '/m²',
        discount: 17,
        desc: 'Gia công từ tấm Inox 304 vàng đồng chống oxy hóa tuyệt đối ngoài trời, đường cắt Laser Fiber tinh xảo, sang trọng cho bảng hiệu công ty và showroom.'
      },
      {
        id: 'p3',
        group: 'chu-noi',
        categoryLabel: 'Chữ nổi Tôn sơn tĩnh điện',
        name: 'Chữ Tôn Sơn Tĩnh Điện',
        driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
        oldPrice: 2100000,
        salePrice: 1780000,
        unit: '/m²',
        discount: 15,
        desc: 'Chữ tôn kẽm dày dặn sơn tĩnh điện bám màu bền bỉ theo thời gian, chuyên dùng cho bộ chữ kích thước lớn lắp trên nóc tòa nhà, nhà xưởng.'
      },
      {
        id: 'p4',
        group: 'chu-noi',
        categoryLabel: 'Chữ nổi Alu',
        name: 'Chữ nổi Alu',
        driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
        oldPrice: 1250000,
        salePrice: 1050000,
        unit: '/m²',
        discount: 16,
        desc: 'Chữ nổi Aluminium nhẹ, chịu nhiệt và thời tiết nắng mưa tốt, đa dạng màu sắc (vàng gương, đen, đỏ, trắng), tối ưu chi phí đầu tư.'
      },

      // 2. Bảng hiệu hộp đèn
      {
        id: 'p5',
        group: 'hop-den',
        categoryLabel: 'Hộp đèn bạt Hiflex / bạt 3M',
        name: 'Hộp đèn in bạt Hiflex',
        driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
        oldPrice: 680000,
        salePrice: 550000,
        unit: '/m²',
        discount: 19,
        desc: 'In kỹ thuật số độ phân giải cao trên bạt Hiflex xuyên sáng hoặc bạt 3M cao cấp, khung sắt hộp mạ kẽm chắc chắn, chiếu sáng LED tiết kiệm điện.'
      },
      {
        id: 'p6',
        group: 'hop-den',
        categoryLabel: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
        name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
        oldPrice: 1450000,
        salePrice: 1190000,
        unit: '/cái',
        discount: 18,
        desc: 'Mặt Mica hút nổi 2 mặt in UV trực tiếp sắc nét, khung nhôm định hình bền đẹp, chân sắt treo tường gọn gàng thu hút khách đi đường 2 chiều.'
      },
      {
        id: 'p7',
        group: 'hop-den',
        categoryLabel: 'Hộp đèn siêu mỏng (tranh điện)',
        name: 'Hộp đèn siêu mỏng',
        driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
        oldPrice: 1550000,
        salePrice: 1290000,
        unit: '/bộ',
        discount: 17,
        desc: 'Tranh điện khung nhôm nắp bật hoặc nam châm siêu mỏng chỉ 1.5–2cm, ánh sáng đều đẹp, dễ dàng thay thế nội dung poster cho nhà hàng, spa, rạp phim.'
      },
      {
        id: 'p8',
        group: 'hop-den',
        categoryLabel: 'Hộp đèn LED vẫy',
        name: 'Hộp Đèn LED Vẫy',
        driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
        oldPrice: 1950000,
        salePrice: 1620000,
        unit: '/bộ',
        discount: 17,
        desc: 'Biển vẫy gắn bóng LED ruồi siêu sáng 2 mặt, lập trình hiệu ứng nhấp nháy nổi bật vào ban đêm, chống nước ngoài trời cực tốt.'
      },

      // 3. Bảng hiệu đèn LED & Điện tử
      {
        id: 'p9',
        group: 'den-led',
        categoryLabel: 'Bảng hiệu LED ma trận (chạy chữ)',
        name: 'Biển LED ma trận',
        driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
        oldPrice: 6800000,
        salePrice: 5750000,
        unit: '/m²',
        discount: 15,
        desc: 'Module LED P10/P5 ngoài trời độ sáng cao, hỗ trợ thay đổi nội dung chạy chữ nhanh chóng ngay trên điện thoại qua WiFi.'
      },
      {
        id: 'p10',
        group: 'den-led',
        categoryLabel: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
        name: 'Thi công đèn Neon Sign LED',
        driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
        oldPrice: 1800000,
        salePrice: 1490000,
        unit: '/bộ',
        discount: 17,
        desc: 'Uốn chữ nghệ thuật bằng dây LED Neon Flex silicon 12V an toàn, không tỏa nhiệt, đa sắc màu tạo điểm nhấn check-in cực ấn tượng.'
      },
      {
        id: 'p11',
        group: 'den-led',
        categoryLabel: 'Màn hình LED quảng cáo',
        name: 'Màn hình LED quảng cáo',
        driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
        oldPrice: 16500000,
        salePrice: 14200000,
        unit: '/m²',
        discount: 14,
        desc: 'Thi công màn hình LED Full Color trong nhà và ngoài trời (P2.5, P3, P4, P5), trình chiếu video sắc nét, độ bền và độ ổn định cao.'
      },

      // 4. Mặt dựng & Trang trí nội ngoại thất
      {
        id: 'p12',
        group: 'mat-dung',
        categoryLabel: 'Ốp mặt dựng Alu (Aluminium)',
        name: 'Thi công tấm Alu',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        oldPrice: 780000,
        salePrice: 640000,
        unit: '/m²',
        discount: 18,
        desc: 'Ốp mặt dựng Aluminium phẳng mịn, phay rãnh gấp mép kỹ thuật cao trên hệ khung sắt mạ kẽm chắc chắn, nâng tầm mặt tiền kinh doanh.'
      },
      {
        id: 'p13',
        group: 'mat-dung',
        categoryLabel: 'Vách ngăn CNC / Cắt khắc Laser',
        name: 'Vách ngăn CNC',
        driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
        oldPrice: 1350000,
        salePrice: 1120000,
        unit: '/m²',
        discount: 17,
        desc: 'Cắt CNC hoa văn sắc nét trên gỗ MDF, nhựa PVC Foam, Mica, Alu trang trí văn phòng, nhà hàng, spa và không gian nội thất hiện đại.'
      },
      {
        id: 'p14',
        group: 'mat-dung',
        categoryLabel: 'Tranh dán tường, decal kính văn phòng',
        name: 'Tranh Dán Tường 3D',
        driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
        oldPrice: 380000,
        salePrice: 295000,
        unit: '/m²',
        discount: 22,
        desc: 'In UV tranh dán tường 3D vải lụa cao cấp và dán decal mờ cắt logo kính văn phòng sắc nét, bền màu, dễ vệ sinh lau chùi.'
      },

      // 5. Dịch vụ theo ngành nghề
      {
        id: 'p15',
        group: 'nganh-nghe',
        categoryLabel: 'Bảng hiệu Spa / Thẩm mỹ viện',
        name: 'Bảng Quảng Cáo Spa',
        driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
        oldPrice: 6500000,
        salePrice: 5490000,
        unit: '/trọn gói',
        discount: 16,
        desc: 'Thiết kế sang trọng, tinh tế với nền Alu/lam sóng kết hợp chữ nổi Inox vàng gương hắt LED ấm, tạo thiện cảm và đẳng cấp cho Spa.'
      },
      {
        id: 'p16',
        group: 'nganh-nghe',
        categoryLabel: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
        name: 'Bảng hiệu Quán Cafe',
        driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
        oldPrice: 5800000,
        salePrice: 4850000,
        unit: '/trọn gói',
        discount: 16,
        desc: 'Phong cách trẻ trung, thu hút với chữ nổi phát sáng, hộp đèn hút nổi và đèn rọi mặt tiền giúp quán Cafe nổi bật cả ngày lẫn đêm.'
      },
      {
        id: 'p17',
        group: 'nganh-nghe',
        categoryLabel: 'Bảng hiệu Shop thời trang / Showroom',
        name: 'Bảng hiệu Shop thời trang',
        driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
        oldPrice: 7200000,
        salePrice: 5990000,
        unit: '/trọn gói',
        discount: 17,
        desc: 'Thi công bảng hiệu mặt tiền ấn tượng theo đúng bộ nhận diện thương hiệu, giúp Shop thời trang & Showroom thu hút tối đa khách hàng.'
      },
      {
        id: 'p18',
        group: 'nganh-nghe',
        categoryLabel: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
        name: 'Bảng hiệu Công ty',
        driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
        oldPrice: 4200000,
        salePrice: 3500000,
        unit: '/trọn gói',
        discount: 17,
        desc: 'Biển tên công ty Inox ăn mòn, Mica in UV, bảng hiệu mặt tiền văn phòng và nhà xưởng chuẩn quy định pháp lý, bền đẹp dài lâu.'
      }
    ];

    // Dữ liệu 4 Dự án đã làm thực tế
    const projectsData = [
      {
        id: 'pr1',
        category: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
        name: 'Quán sữa chua cô Tây',
        driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
        location: 'TP. Đà Nẵng',
        desc: 'Thi công trọn gói mặt dựng Alu kết hợp hệ chữ nổi sáng LED và trang trí mặt tiền nổi bật cho Quán sữa chua cô Tây.'
      },
      {
        id: 'pr2',
        category: 'Hộp đèn / LED vẫy',
        name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
        driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
        location: 'Hải Châu, Đà Nẵng',
        desc: 'Thi công hạng mục hộp đèn quảng cáo, bảng hiệu nhận diện và đèn LED mặt tiền chuẩn tiêu chuẩn thương hiệu cho văn phòng bảo hiểm nhân thọ Hàn Quốc.'
      },
      {
        id: 'pr3',
        category: 'Backdrop lễ tân / Văn phòng',
        name: 'Backdrop Quầy Lễ Tân',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        location: 'TP. Đà Nẵng',
        desc: 'Thiết kế và lắp đặt Backdrop quầy lễ tân văn phòng với logo chữ nổi hắt sáng chân sang trọng, nâng tầm hình ảnh doanh nghiệp.'
      },
      {
        id: 'pr4',
        category: 'Chữ nổi nghệ thuật / Neon Sign',
        name: 'Chữ nổi nghệ thuật',
        driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
        location: 'TP. Đà Nẵng',
        desc: 'Gia công bộ chữ nổi nghệ thuật kết hợp ánh sáng Neon Sign tinh tế, tạo không gian thẩm mỹ thu hút khách hàng.'
      }
    ];

    // Dữ liệu 4 Bài viết Tin tức trang chủ
    const newsData = [
      {
        id: 'n1',
        title: 'Nên chọn chữ nổi Mica hay chữ nổi Inox 304 cho bảng hiệu mặt tiền?',
        date: '20/12/2026',
        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
        excerpt: 'So sánh độ bền, hiệu ứng ánh sáng và chi phí giữa chữ nổi Mica phát sáng và Inox 304 vàng gương để chọn giải pháp tối ưu.',
        content: 'Chữ nổi Mica Đài Loan mang đến khả năng xuyên sáng rực rỡ vào ban đêm, đa dạng màu sắc và chi phí hợp lý, rất thích hợp cho quán ăn, shop thời trang và quán cafe. Trong khi đó, chữ nổi Inox 304 (vàng gương, trắng xước, đồng) nổi bật bởi sự sang trọng, độ bền vượt trội trước thời tiết ven biển Đà Nẵng. Giải pháp được ưa chuộng nhất hiện nay là kết hợp mặt Mica kết hợp viền Inox vàng gương để tối ưu cả độ sang lẫn độ sáng.'
      },
      {
        id: 'n2',
        title: 'Bí quyết thiết kế bảng hiệu Quán Cafe và Spa thu hút khách từ xa',
        date: '15/12/2026',
        driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
        excerpt: 'Hướng dẫn chọn màu sắc, font chữ dễ đọc và bố trí hộp đèn vẫy 2 mặt giúp tăng lượt khách ghé cửa hàng.',
        content: 'Một bảng hiệu đẹp cần đảm bảo nguyên tắc 3 giây: người đi đường có thể đọc rõ tên thương hiệu và dịch vụ chính chỉ trong 3 giây lướt qua. Với Spa và Quán Cafe, bạn nên chọn nền mặt dựng Alu màu trầm hoặc trung tính kết hợp chữ nổi sáng LED ấm, đồng thời lắp thêm hộp đèn Mica hút nổi vuông góc với vỉa hè để đón tầm nhìn từ hai chiều lưu thông.'
      },
      {
        id: 'n3',
        title: 'Ưu điểm khi ốp mặt dựng Alu ngoài trời tại khu vực miền Trung',
        date: '08/12/2026',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        excerpt: 'Tại sao tấm Aluminium (Alu) luôn là vật liệu số 1 cho mặt tiền showroom, cửa hàng và tòa nhà tại Đà Nẵng?',
        content: 'Khí hậu nắng nóng kết hợp mưa bão tại Đà Nẵng đòi hỏi vật liệu mặt dựng phải có độ bền kết cấu cao. Tấm ốp Aluminium ngoài trời có trọng lượng nhẹ, chống ăn mòn, cách nhiệt tốt và dễ tạo hình phẳng mịn. Khi thi công đúng kỹ thuật khung sắt mạ kẽm và keo kết cấu chuyên dụng tại Thịnh Vũ, mặt dựng Alu có tuổi thọ lên đến 7–10 năm.'
      },
      {
        id: 'n4',
        title: 'Xu hướng sử dụng đèn LED Neon Sign và Hộp đèn siêu mỏng năm 2026',
        date: '02/12/2026',
        driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
        excerpt: 'Khám phá cách kết hợp tranh điện siêu mỏng và đèn Neon Flex giúp không gian kinh doanh hiện đại và tiết kiệm điện.',
        content: 'Đèn LED Neon Sign thế hệ mới dùng dây silicon dẻo nguồn 12V vừa an toàn, không vỡ như thủy tinh cũ vừa tiết kiệm điện năng đến 70%. Kết hợp cùng hộp đèn siêu mỏng (tranh điện) trưng bày menu hoặc sản phẩm chủ lực giúp cửa hàng trở nên chuyên nghiệp, sắc nét và cực kỳ bắt mắt trên mạng xã hội.'
      }
    ];

    // ==================== RENDER SẢN PHẨM CHUẨN FLATSOME ====================
    function renderProductCard(item) {
      return `
        <article class="flatsome-product-card">
          <div class="product-img-wrap cursor-pointer" onclick="openProductDetail('${item.id}')">
            <span class="flatsome-sale-badge">-${item.discount}%</span>
            <img
              src="${driveImg(item.driveId)}"
              alt="${item.name}"
              loading="lazy"
              onerror="${driveFallbackAttr(item.driveId, item.name)}"
            />
          </div>
          <div class="p-2.5 sm:p-3.5 flex flex-col flex-1 justify-between gap-2">
            <div>
              <div class="text-[10px] uppercase tracking-wide text-slate-400 leading-tight mb-1 break-words">
                ${item.categoryLabel}
              </div>
              <h3 onclick="openProductDetail('${item.id}')" class="cursor-pointer text-[12.5px] sm:text-[13.5px] font-medium text-slate-800 hover:text-brand-primary leading-snug break-words">
                ${item.name}
              </h3>
            </div>

            <div class="space-y-2 pt-1">
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5 leading-tight">
                <del class="text-[11px] sm:text-xs text-slate-400 font-normal">${formatVND(item.oldPrice)}</del>
                <ins class="no-underline text-[13px] sm:text-[14px] font-bold text-brand-red">${formatVND(item.salePrice)}<span class="text-[10.5px] font-normal text-slate-500">${item.unit}</span></ins>
              </div>
              <div class="grid grid-cols-2 gap-1.5">
                <button type="button" onclick="addToCart('${item.id}')" class="py-1.5 px-2 rounded bg-brand-primary hover:bg-brand-light text-white text-[11px] font-semibold transition flex items-center justify-center gap-1">
                  <i class="fa-solid fa-cart-plus text-[10px]"></i>
                  <span>Thêm giỏ</span>
                </button>
                <button type="button" onclick="openProductDetail('${item.id}')" class="py-1.5 px-2 rounded bg-slate-100 hover:bg-slate-200 text-slate-700 text-[11px] font-semibold transition">
                  Chi tiết
                </button>
              </div>
            </div>
          </div>
        </article>
      `;
    }

    function renderAllSections() {
      const groupMap = {
        'chu-noi': document.getElementById('grid-chu-noi'),
        'hop-den': document.getElementById('grid-hop-den'),
        'den-led': document.getElementById('grid-den-led'),
        'mat-dung': document.getElementById('grid-mat-dung'),
        'nganh-nghe': document.getElementById('grid-nganh-nghe')
      };

      Object.keys(groupMap).forEach(groupKey => {
        const list = productsData.filter(p => p.group === groupKey);
        groupMap[groupKey].innerHTML = list.map(renderProductCard).join('');
      });

      // Render Dự án đã làm
      document.getElementById('grid-du-an').innerHTML = projectsData.map(pr => `
        <article class="flatsome-product-card cursor-pointer" onclick="openProjectDetail('${pr.id}')">
          <div class="product-img-wrap">
            <img
              src="${driveImg(pr.driveId)}"
              alt="${pr.name}"
              loading="lazy"
              onerror="${driveFallbackAttr(pr.driveId, pr.name)}"
            />
          </div>
          <div class="p-3 sm:p-3.5 flex flex-col flex-1 justify-between gap-1.5">
            <div>
              <div class="text-[10px] uppercase tracking-wide text-brand-accent font-semibold mb-1 break-words">
                ${pr.category}
              </div>
              <h3 class="text-[13px] sm:text-[14px] font-semibold text-slate-800 hover:text-brand-primary leading-snug break-words">
                ${pr.name}
              </h3>
            </div>
            <div class="text-[11px] text-slate-500 pt-1 flex items-center justify-between border-t border-slate-100 mt-1">
              <span><i class="fa-solid fa-location-dot text-brand-primary mr-1"></i>${pr.location}</span>
              <span class="text-brand-primary font-semibold">Xem ảnh &rarr;</span>
            </div>
          </div>
        </article>
      `).join('');

      // Render Tin tức
      document.getElementById('grid-tin-tuc').innerHTML = newsData.map(post => `
        <article class="flatsome-product-card cursor-pointer" onclick="openNewsDetail('${post.id}')">
          <div class="w-full aspect-[16/10] overflow-hidden bg-slate-100">
            <img
              src="${driveImg(post.driveId)}"
              alt="${post.title}"
              loading="lazy"
              class="w-full h-full object-cover transition-transform duration-300 hover:scale-105"
              onerror="${driveFallbackAttr(post.driveId, post.title)}"
            />
          </div>
          <div class="p-3 sm:p-3.5 flex flex-col flex-1 justify-between gap-2">
            <div>
              <div class="text-[10px] text-slate-400 mb-1"><i class="fa-regular fa-calendar mr-1"></i>${post.date}</div>
              <h3 class="text-[12.5px] sm:text-[13.5px] font-bold text-slate-800 hover:text-brand-primary leading-snug break-words">
                ${post.title}
              </h3>
              <p class="text-[11.5px] text-slate-600 mt-1.5 leading-relaxed line-clamp-3">
                ${post.excerpt}
              </p>
            </div>
            <div class="text-[11px] font-semibold text-brand-primary pt-1">Đọc tiếp &rarr;</div>
          </div>
        </article>
      `).join('');
    }

    // ==================== BANNER TỰ TRƯỢT 3 GIÂY (HỖ TRỢ VUỐT MOBILE) ====================
    let currentBannerIndex = 0;
    const totalBanners = 2;
    let bannerTimer = null;

    function goToBanner(idx) {
      currentBannerIndex = (idx + totalBanners) % totalBanners;
      const track = document.getElementById('heroBannerTrack');
      track.style.transform = `translateX(-${currentBannerIndex * 100}%)`;

      document.querySelectorAll('.banner-dot').forEach((dot, i) => {
        if (i === currentBannerIndex) {
          dot.className = 'banner-dot w-5 md:w-7 h-1.5 md:h-2 rounded-full bg-amber-400 transition-all';
        } else {
          dot.className = 'banner-dot w-2 md:w-2.5 h-1.5 md:h-2 rounded-full bg-white/60 transition-all';
        }
      });
    }

    function startBannerAutoSlide() {
      stopBannerAutoSlide();
      bannerTimer = setInterval(() => {
        goToBanner(currentBannerIndex + 1);
      }, 3000); // Tự trượt đúng 3 giây
    }

    function stopBannerAutoSlide() {
      if (bannerTimer) clearInterval(bannerTimer);
    }

    // ==================== GIỎ HÀNG & THÔNG BÁO TOAST ====================
    let cart = [];

    function showToast(msg) {
      const box = document.getElementById('toastBox');
      box.textContent = msg;
      box.classList.remove('hidden');
      clearTimeout(box._t);
      box._t = setTimeout(() => box.classList.add('hidden'), 3200);
    }

    function addToCart(productId) {
      const prod = productsData.find(p => p.id === productId);
      if (!prod) return;
      const existing = cart.find(c => c.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...prod, qty: 1 });
      }
      updateCartUI();
      showToast(`Đã thêm "${prod.name}" vào giỏ yêu cầu báo giá.`);
    }

    function changeCartQty(productId, delta) {
      const idx = cart.findIndex(c => c.id === productId);
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) cart.splice(idx, 1);
      updateCartUI();
    }

    function updateCartUI() {
      const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalPrice = cart.reduce((sum, item) => sum + item.salePrice * item.qty, 0);

      document.getElementById('cartCountBadge').textContent = totalQty;
      document.getElementById('cartDrawerCount').textContent = totalQty;
      document.getElementById('cartTotalAmount').textContent = formatVND(totalPrice);

      const container = document.getElementById('cartItemsContainer');
      if (cart.length === 0) {
        container.innerHTML = `
          <div class="text-center py-10 text-slate-400 space-y-2">
            <i class="fa-solid fa-cart-shopping text-3xl opacity-40"></i>
            <p class="text-xs">Chưa có sản phẩm nào trong giỏ hàng.</p>
          </div>
        `;
        return;
      }

      container.innerHTML = cart.map(item => `
        <div class="flex gap-3 p-2.5 rounded-lg border border-slate-100 bg-slate-50/70">
          <img src="${driveImg(item.driveId)}" alt="${item.name}" class="w-14 h-14 rounded object-cover shrink-0 bg-white border border-slate-200" onerror="${driveFallbackAttr(item.driveId, item.name)}" />
          <div class="flex-1 min-w-0">
            <div class="text-xs font-semibold text-slate-800 leading-snug break-words">${item.name}</div>
            <div class="text-xs font-bold text-brand-red mt-0.5">${formatVND(item.salePrice)} ${item.unit}</div>
            <div class="flex items-center gap-2 mt-1.5">
              <button type="button" onclick="changeCartQty('${item.id}', -1)" class="w-6 h-6 rounded bg-white border border-slate-300 text-xs font-bold hover:bg-slate-100">-</button>
              <span class="text-xs font-semibold w-5 text-center">${item.qty}</span>
              <button type="button" onclick="changeCartQty('${item.id}', 1)" class="w-6 h-6 rounded bg-white border border-slate-300 text-xs font-bold hover:bg-slate-100">+</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    // ==================== MODAL CHI TIẾT ====================
    function openDetailModal(html) {
      document.getElementById('detailModalBody').innerHTML = html;
      const modal = document.getElementById('detailModal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      const modal = document.getElementById('detailModal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openProductDetail(id) {
      const p = productsData.find(item => item.id === id);
      if (!p) return;
      openDetailModal(`
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
          <div class="relative rounded-lg overflow-hidden bg-slate-100 border border-slate-200 aspect-square">
            <span class="flatsome-sale-badge">-${p.discount}%</span>
            <img src="${driveImg(p.driveId)}" alt="${p.name}" class="w-full h-full object-cover" onerror="${driveFallbackAttr(p.driveId, p.name)}" />
          </div>
          <div class="space-y-3">
            <div class="text-[11px] uppercase font-semibold text-brand-accent">${p.categoryLabel}</div>
            <h3 class="text-lg font-bold text-brand-primary leading-snug">${p.name}</h3>
            <div class="flex items-baseline gap-2.5">
              <del class="text-sm text-slate-400">${formatVND(p.oldPrice)}</del>
              <span class="text-xl font-extrabold text-brand-red">${formatVND(p.salePrice)}<span class="text-xs font-normal text-slate-500">${p.unit}</span></span>
            </div>
            <p class="text-sm text-slate-600 leading-relaxed">${p.desc}</p>
            <ul class="text-xs text-slate-600 space-y-1 bg-slate-50 p-3 rounded-lg border border-slate-100">
              <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Khảo sát, đo đạc miễn phí tại TP. Đà Nẵng</li>
              <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Thiết kế duyệt mẫu trước khi sản xuất</li>
              <li><i class="fa-solid fa-check text-emerald-600 mr-1.5"></i>Bảo hành kỹ thuật và ánh sáng dài hạn</li>
            </ul>
            <div class="flex flex-wrap gap-2 pt-2">
              <button type="button" onclick="addToCart('${p.id}'); closeDetailModal();" class="flex-1 py-2.5 px-4 rounded-lg bg-brand-primary hover:bg-brand-light text-white font-bold text-xs uppercase transition">
                <i class="fa-solid fa-cart-plus mr-1.5"></i>Thêm vào giỏ
              </button>
              <a href="tel:0905260210" class="flex-1 py-2.5 px-4 rounded-lg bg-brand-accent hover:bg-brand-accentHover text-white font-bold text-xs uppercase text-center transition">
                <i class="fa-solid fa-phone mr-1.5"></i>0905.260.210
              </a>
            </div>
          </div>
        </div>
      `);
    }

    function openProjectDetail(id) {
      const pr = projectsData.find(item => item.id === id);
      if (!pr) return;
      openDetailModal(`
        <div class="space-y-4">
          <div class="rounded-lg overflow-hidden bg-slate-100 border border-slate-200 max-h-[380px]">
            <img src="${driveImg(pr.driveId)}" alt="${pr.name}" class="w-full h-full object-cover" onerror="${driveFallbackAttr(pr.driveId, pr.name)}" />
          </div>
          <div class="space-y-2">
            <div class="text-xs font-semibold uppercase text-brand-accent">${pr.category} • ${pr.location}</div>
            <h3 class="text-lg font-bold text-brand-primary">${pr.name}</h3>
            <p class="text-sm text-slate-600 leading-relaxed">${pr.desc}</p>
            <div class="pt-2">
              <a href="#form-bao-gia" onclick="closeDetailModal()" class="inline-flex items-center gap-2 px-5 py-2.5 rounded-lg bg-brand-primary hover:bg-brand-light text-white text-xs font-bold uppercase transition">
                <span>Yêu cầu thi công mẫu tương tự</span>
                <i class="fa-solid fa-arrow-right"></i>
              </a>
            </div>
          </div>
        </div>
      `);
    }

    function openNewsDetail(id) {
      const post = newsData.find(item => item.id === id);
      if (!post) return;
      openDetailModal(`
        <div class="space-y-4">
          <div class="text-xs text-slate-400"><i class="fa-regular fa-calendar mr-1"></i>${post.date} • CÔNG TY TNHH MTV THỊNH VŨ</div>
          <h3 class="text-lg sm:text-xl font-bold text-brand-primary leading-snug">${post.title}</h3>
          <div class="rounded-lg overflow-hidden max-h-[300px] border border-slate-200">
            <img src="${driveImg(post.driveId)}" alt="${post.title}" class="w-full h-full object-cover" onerror="${driveFallbackAttr(post.driveId, post.title)}" />
          </div>
          <p class="text-sm text-slate-700 leading-relaxed">${post.content}</p>
          <div class="p-3.5 rounded-lg bg-slate-50 border border-slate-200 text-xs text-slate-600 flex flex-wrap items-center justify-between gap-2">
            <span>Cần tư vấn trực tiếp cho công trình của bạn?</span>
            <a href="tel:0905260210" class="font-bold text-brand-primary hover:underline">Gọi ngay: 0905.260.210</a>
          </div>
        </div>
      `);
    }

    // ==================== TÌM KIẾM KHÔNG DẤU TIẾNG VIỆT ====================
    function normalizeVN(str) {
      return str.normalize('NFD').replace(/[\u0300-\u036f]/g, '').replace(/đ/g, 'd').replace(/Đ/g, 'D').toLowerCase();
    }

    function setupSearch() {
      const input = document.getElementById('searchInput');
      const dropdown = document.getElementById('searchResultsDropdown');
      const form = document.getElementById('headerSearchForm');

      function doSearch(query) {
        const q = normalizeVN(query.trim());
        if (!q) {
          dropdown.classList.add('hidden');
          return;
        }
        const matches = productsData.filter(p =>
          normalizeVN(p.name).includes(q) || normalizeVN(p.categoryLabel).includes(q)
        );

        if (matches.length === 0) {
          dropdown.innerHTML = `<div class="p-4 text-xs text-slate-500 text-center">Không tìm thấy sản phẩm phù hợp với "${query}".</div>`;
        } else {
          dropdown.innerHTML = matches.map(m => `
            <div onclick="openProductDetail('${m.id}'); document.getElementById('searchResultsDropdown').classList.add('hidden');" class="flex items-center gap-3 p-2.5 hover:bg-slate-50 cursor-pointer border-b border-slate-100 last:border-0">
              <img src="${driveImg(m.driveId)}" alt="${m.name}" class="w-10 h-10 rounded object-cover shrink-0 border border-slate-200" onerror="${driveFallbackAttr(m.driveId, m.name)}" />
              <div class="min-w-0 flex-1">
                <div class="text-xs font-semibold text-slate-800 truncate">${m.name}</div>
                <div class="text-[11px] font-bold text-brand-red">${formatVND(m.salePrice)}${m.unit}</div>
              </div>
            </div>
          `).join('');
        }
        dropdown.classList.remove('hidden');
      }

      input.addEventListener('input', e => doSearch(e.target.value));
      form.addEventListener('submit', e => {
        e.preventDefault();
        doSearch(input.value);
      });

      document.addEventListener('click', e => {
        if (!form.contains(e.target) && !dropdown.contains(e.target)) {
          dropdown.classList.add('hidden');
        }
      });
    }

    // ==================== KHỞI TẠO SỰ KIỆN KHI TẢI TRANG ====================
    document.addEventListener('DOMContentLoaded', () => {
      renderAllSections();
      updateCartUI();
      setupSearch();
      startBannerAutoSlide();

      // Điều khiển Banner
      document.getElementById('bannerPrevBtn').addEventListener('click', () => {
        goToBanner(currentBannerIndex - 1);
        startBannerAutoSlide();
      });
      document.getElementById('bannerNextBtn').addEventListener('click', () => {
        goToBanner(currentBannerIndex + 1);
        startBannerAutoSlide();
      });
      document.querySelectorAll('.banner-dot').forEach(dot => {
        dot.addEventListener('click', () => {
          goToBanner(Number(dot.dataset.slide));
          startBannerAutoSlide();
        });
      });

      // Tạm dừng khi rê chuột & hỗ trợ vuốt tay trên điện thoại
      const bannerEl = document.getElementById('heroBannerViewport');
      bannerEl.addEventListener('mouseenter', stopBannerAutoSlide);
      bannerEl.addEventListener('mouseleave', startBannerAutoSlide);

      let touchStartX = 0;
      bannerEl.addEventListener('touchstart', e => {
        touchStartX = e.changedTouches[0].clientX;
        stopBannerAutoSlide();
      }, { passive: true });

      bannerEl.addEventListener('touchend', e => {
        const diff = e.changedTouches[0].clientX - touchStartX;
        if (Math.abs(diff) > 35) {
          goToBanner(diff < 0 ? currentBannerIndex + 1 : currentBannerIndex - 1);
        }
        startBannerAutoSlide();
      }, { passive: true });

      // Mobile Menu Drawer
      const mobileMenuDrawer = document.getElementById('mobileMenuDrawer');
      const mobileMenuOverlay = document.getElementById('mobileMenuOverlay');
      function openMobileMenu() {
        mobileMenuOverlay.classList.remove('hidden');
        mobileMenuDrawer.classList.remove('-translate-x-full');
      }
      function closeMobileMenu() {
        mobileMenuOverlay.classList.add('hidden');
        mobileMenuDrawer.classList.add('-translate-x-full');
      }
      document.getElementById('mobileMenuBtn').addEventListener('click', openMobileMenu);
      document.getElementById('mobileMenuCloseBtn').addEventListener('click', closeMobileMenu);
      mobileMenuOverlay.addEventListener('click', closeMobileMenu);
      document.querySelectorAll('.mobile-nav-link').forEach(link => {
        link.addEventListener('click', closeMobileMenu);
      });
      document.querySelectorAll('.mobile-accordion-btn').forEach(btn => {
        btn.addEventListener('click', () => {
          const panel = btn.nextElementSibling;
          const icon = btn.querySelector('i');
          panel.classList.toggle('hidden');
          icon.classList.toggle('rotate-180');
        });
      });

      // Cart Drawer
      const cartDrawer = document.getElementById('cartDrawer');
      const cartOverlay = document.getElementById('cartOverlay');
      function openCart() {
        cartOverlay.classList.remove('hidden');
        cartDrawer.classList.remove('translate-x-full');
      }
      function closeCart() {
        cartOverlay.classList.add('hidden');
        cartDrawer.classList.add('translate-x-full');
      }
      document.getElementById('cartOpenBtn').addEventListener('click', openCart);
      document.getElementById('cartCloseBtn').addEventListener('click', closeCart);
      cartOverlay.addEventListener('click', closeCart);

      document.getElementById('cartCheckoutBtn').addEventListener('click', () => {
        if (cart.length === 0) {
          showToast('Vui lòng chọn ít nhất 1 sản phẩm trước khi gửi báo giá.');
          return;
        }
        const summary = cart.map(c => `${c.name} (x${c.qty})`).join(', ');
        document.getElementById('qNote').value = `Yêu cầu báo giá các sản phẩm đã chọn: ${summary}`;
        closeCart();
        document.getElementById('form-bao-gia').scrollIntoView({ behavior: 'smooth' });
        showToast('Đã điền danh sách sản phẩm vào Form Báo Giá bên dưới!');
      });

      // Modal đóng
      document.getElementById('detailModalClose').addEventListener('click', closeDetailModal);
      document.getElementById('detailModal').addEventListener('click', e => {
        if (e.target.id === 'detailModal') closeDetailModal();
      });

      // Form Báo giá submit
      document.getElementById('quoteRequestForm').addEventListener('submit', e => {
        e.preventDefault();
        const name = document.getElementById('qName').value.trim();
        const phone = document.getElementById('qPhone').value.trim();
        if (!name || !phone) {
          showToast('Vui lòng nhập đầy đủ họ tên và số điện thoại.');
          return;
        }
        showToast(`Cảm ơn ${name}! Thịnh Vũ đã nhận yêu cầu và sẽ gọi lại số ${phone} ngay.`);
        e.target.reset();
        cart = [];
        updateCartUI();
      });
    });
  </script>
</body>
</html>

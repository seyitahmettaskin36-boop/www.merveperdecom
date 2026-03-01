<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MERVE PERDECİLİK - Bitlis Güroymak | 35 Yıllık Tecrübe</title>
    <meta name="description" content="Bitlis Güroymak'ta 35 yıllık tecrübe ile perde, stor, zebra ve tül hizmeti. Ücretsiz ölçü ve montaj.">
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700&family=Lato:wght@300;400;700&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --gold: #D4AF37;
            --dark: #1a1a1a;
            --cream: #F9F7F2;
            --white: #ffffff;
            --gray: #666;
            --accent: #8B4513;
        }

        body {
            font-family: 'Lato', sans-serif;
            color: var(--dark);
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* Navigation */
        nav {
            position: fixed;
            width: 100%;
            background: rgba(255,255,255,0.98);
            backdrop-filter: blur(10px);
            z-index: 1000;
            padding: 1rem 5%;
            box-shadow: 0 2px 20px rgba(0,0,0,0.1);
            transition: all 0.3s;
        }

        .nav-container {
            max-width: 1400px;
            margin: 0 auto;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-family: 'Playfair Display', serif;
            font-size: 1.8rem;
            font-weight: 700;
            color: var(--dark);
            text-decoration: none;
            letter-spacing: 2px;
        }

        .logo span {
            color: var(--gold);
        }

        .nav-links {
            display: flex;
            gap: 2.5rem;
            list-style: none;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 500;
            position: relative;
            transition: color 0.3s;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -5px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--gold);
            transition: width 0.3s;
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .mobile-menu {
            display: none;
            font-size: 1.5rem;
            cursor: pointer;
        }

        /* Hero Section */
        .hero {
            height: 100vh;
            background: linear-gradient(135deg, rgba(0,0,0,0.5), rgba(0,0,0,0.3)), 
                        url('https://images.unsplash.com/photo-1558618666-fcd25c85cd64?w=1920') center/cover;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
            position: relative;
        }

        .hero-content {
            animation: fadeInUp 1s ease;
            max-width: 800px;
            padding: 0 2rem;
        }

        .hero-badge {
            display: inline-block;
            background: var(--gold);
            color: white;
            padding: 0.5rem 1.5rem;
            border-radius: 25px;
            font-size: 0.9rem;
            margin-bottom: 1.5rem;
            font-weight: 700;
        }

        .hero h1 {
            font-family: 'Playfair Display', serif;
            font-size: 4rem;
            margin-bottom: 1rem;
            letter-spacing: 3px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .hero .location {
            font-size: 1.3rem;
            margin-bottom: 1rem;
            opacity: 0.95;
        }

        .hero p {
            font-size: 1.4rem;
            margin-bottom: 2rem;
            font-weight: 300;
            opacity: 0.95;
        }

        .btn {
            display: inline-block;
            padding: 1rem 3rem;
            background: var(--gold);
            color: white;
            text-decoration: none;
            border-radius: 50px;
            font-weight: 700;
            letter-spacing: 1px;
            transition: all 0.3s;
            border: 2px solid var(--gold);
            cursor: pointer;
        }

        .btn:hover {
            background: transparent;
            color: white;
            border-color: white;
            transform: translateY(-3px);
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
        }

        .btn-outline {
            background: transparent;
            border: 2px solid white;
            margin-left: 1rem;
        }

        .btn-outline:hover {
            background: white;
            color: var(--dark);
        }

        /* Info Bar */
        .info-bar {
            background: var(--dark);
            color: white;
            padding: 1rem 5%;
            text-align: center;
            font-size: 0.95rem;
        }

        .info-bar span {
            margin: 0 1.5rem;
            display: inline-block;
        }

        .info-bar i {
            color: var(--gold);
            margin-right: 0.5rem;
        }

        /* About Section */
        .about {
            padding: 5rem 5%;
            background: var(--cream);
        }

        .about-content {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
        }

        .about-text h2 {
            font-family: 'Playfair Display', serif;
            font-size: 2.5rem;
            margin-bottom: 1.5rem;
            color: var(--dark);
        }

        .about-text h2 span {
            color: var(--gold);
        }

        .experience-badge {
            display: inline-flex;
            align-items: center;
            gap: 1rem;
            background: var(--gold);
            color: white;
            padding: 1rem 2rem;
            border-radius: 10px;
            margin: 1.5rem 0;
            font-weight: 700;
        }

        .experience-badge .number {
            font-size: 2.5rem;
            font-family: 'Playfair Display', serif;
        }

        .about-image {
            position: relative;
            height: 400px;
            background: linear-gradient(135deg, #ddd, #bbb);
            border-radius: 20px;
            overflow: hidden;
            box-shadow: 0 20px 40px rgba(0,0,0,0.1);
        }

        .about-image::before {
            content: 'Dükkan Fotoğrafı';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            color: #666;
            font-size: 1.2rem;
        }

        /* Portfolio Section - YAPTIKLARIMIZ */
        .portfolio {
            padding: 5rem 5%;
            background: var(--dark);
            color: white;
        }

        .portfolio .section-title {
            color: white;
            text-align: center;
            font-family: 'Playfair Display', serif;
            font-size: 2.8rem;
            margin-bottom: 1rem;
        }

        .portfolio .section-title::after {
            content: '';
            display: block;
            width: 80px;
            height: 3px;
            background: var(--gold);
            margin: 1rem auto;
        }

        .portfolio .section-subtitle {
            text-align: center;
            color: #aaa;
            margin-bottom: 3rem;
            font-size: 1.1rem;
        }

        .portfolio-grid {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 2rem;
        }

        .portfolio-item {
            position: relative;
            height: 350px;
            border-radius: 15px;
            overflow: hidden;
            cursor: pointer;
            background: linear-gradient(135deg, #444, #666);
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
        }

        .portfolio-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s;
        }

        .portfolio-overlay {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: linear-gradient(to top, rgba(0,0,0,0.9), transparent);
            padding: 2rem;
            transform: translateY(100%);
            transition: transform 0.3s;
        }

        .portfolio-item:hover .portfolio-overlay {
            transform: translateY(0);
        }

        .portfolio-item:hover img {
            transform: scale(1.1);
        }

        .portfolio-location {
            color: var(--gold);
            font-size: 0.9rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .portfolio-title {
            font-family: 'Playfair Display', serif;
            font-size: 1.5rem;
            margin-top: 0.5rem;
        }

        .portfolio-desc {
            color: #ccc;
            font-size: 0.95rem;
            margin-top: 0.5rem;
        }

        .portfolio-placeholder {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            text-align: center;
            color: #999;
        }

        .portfolio-placeholder strong {
            display: block;
            margin-bottom: 0.5rem;
            font-size: 1.2rem;
        }

        /* Products Section */
        .products {
            padding: 5rem 5%;
            background: white;
        }

        .section-title {
            text-align: center;
            font-family: 'Playfair Display', serif;
            font-size: 2.8rem;
            margin-bottom: 1rem;
        }

        .section-subtitle {
            text-align: center;
            color: var(--gray);
            margin-bottom: 3rem;
            font-size: 1.1rem;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 80px;
            height: 3px;
            background: var(--gold);
            margin: 1rem auto;
        }

        .products-grid {
            max-width: 1400px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .product-card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 5px 20px rgba(0,0,0,0.08);
            transition: all 0.3s;
            position: relative;
            border: 1px solid #eee;
        }

        .product-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 40px rgba(0,0,0,0.15);
        }

        .product-image {
            height: 280px;
            background: linear-gradient(135deg, #e0e0e0, #f0f0f0);
            position: relative;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #999;
        }

        .product-image img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .product-placeholder {
            font-size: 1rem;
            text-align: center;
            padding: 2rem;
        }

        .product-info {
            padding: 1.5rem;
        }

        .product-category {
            color: var(--gold);
            font-size: 0.875rem;
            font-weight: 700;
            text-transform: uppercase;
            letter-spacing: 1px;
        }

        .product-title {
            font-family: 'Playfair Display', serif;
            font-size: 1.4rem;
            margin: 0.5rem 0;
        }

        .product-desc {
            color: var(--gray);
            font-size: 0.95rem;
            margin-bottom: 1rem;
        }

        .whatsapp-btn {
            width: 100%;
            padding: 0.875rem;
            background: #25D366;
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 1rem;
            font-weight: 600;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 0.5rem;
            text-decoration: none;
        }

        .whatsapp-btn:hover {
            background: #128C7E;
            transform: scale(1.02);
        }

        /* Services */
        .services {
            padding: 5rem 5%;
            background: var(--cream);
        }

        .services-grid {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 3rem;
            text-align: center;
        }

        .service {
            padding: 2rem;
            background: white;
            border-radius: 15px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.08);
            transition: all 0.3s;
        }

        .service:hover {
            transform: translateY(-5px);
            box-shadow: 0 15px 40px rgba(0,0,0,0.15);
        }

        .service-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
        }

        .service h3 {
            font-family: 'Playfair Display', serif;
            margin-bottom: 1rem;
            color: var(--gold);
        }

        /* Contact Section */
        .contact {
            padding: 5rem 5%;
            background: var(--dark);
            color: white;
        }

        .contact-content {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
        }

        .contact-info h2 {
            font-family: 'Playfair Display', serif;
            font-size: 2.5rem;
            margin-bottom: 2rem;
            color: white;
        }

        .contact-info h2 span {
            color: var(--gold);
        }

        .contact-details {
            margin-bottom: 2rem;
        }

        .contact-item {
            margin-bottom: 1.5rem;
            display: flex;
            align-items: flex-start;
            gap: 1rem;
            padding: 1rem;
            background: rgba(255,255,255,0.05);
            border-radius: 10px;
            border: 1px solid rgba(212,175,55,0.2);
        }

        .contact-icon {
            font-size: 1.5rem;
            color: var(--gold);
        }

        .contact-text strong {
            display: block;
            margin-bottom: 0.25rem;
            color: white;
        }

        .contact-text {
            color: #aaa;
            line-height: 1.5;
        }

        .map-container {
            background: #444;
            border-radius: 15px;
            height: 100%;
            min-height: 400px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #999;
            position: relative;
            overflow: hidden;
        }

        .map-placeholder {
            text-align: center;
            padding: 2rem;
        }

        /* Footer */
        footer {
            background: #0a0a0a;
            color: white;
            padding: 3rem 5% 1rem;
        }

        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 3rem;
            margin-bottom: 2rem;
        }

        .footer-section h3 {
            font-family: 'Playfair Display', serif;
            color: var(--gold);
            margin-bottom: 1rem;
        }

        .footer-section p, .footer-section a {
            color: #aaa;
            text-decoration: none;
            line-height: 2;
            transition: color 0.3s;
        }

        .footer-section a:hover {
            color: var(--gold);
        }

        .footer-bottom {
            text-align: center;
            padding-top: 2rem;
            border-top: 1px solid #333;
            color: #666;
        }

        /* Floating WhatsApp Button */
        .whatsapp-float {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background: #25D366;
            color: white;
            width: 60px;
            height: 60px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2rem;
            box-shadow: 0 5px 20px rgba(37,211,102,0.4);
            cursor: pointer;
            z-index: 999;
            transition: all 0.3s;
            text-decoration: none;
        }

        .whatsapp-float:hover {
            transform: scale(1.1) rotate(10deg);
            box-shadow: 0 8px 30px rgba(37,211,102,0.6);
        }

        /* Animations */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Mobile Responsive */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }
            
            .mobile-menu {
                display: block;
            }
            
            .hero h1 {
                font-size: 2.5rem;
            }
            
            .hero .btn-outline {
                margin-left: 0;
                margin-top: 1rem;
            }
            
            .about-content,
            .contact-content {
                grid-template-columns: 1fr;
                gap: 2rem;
            }
            
            .info-bar span {
                display: block;
                margin: 0.5rem 0;
            }
            
            .products-grid,
            .portfolio-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <nav>
        <div class="nav-container">
            <a href="#" class="logo">MERVE <span>PERDECİLİK</span></a>
            <ul class="nav-links">
                <li><a href="#home">Ana Sayfa</a></li>
                <li><a href="#about">Hakkımızda</a></li>
                <li><a href="#portfolio">Yaptıklarımız</a></li>
                <li><a href="#products">Ürünler</a></li>
                <li><a href="#services">Hizmetler</a></li>
                <li><a href="#contact">İletişim</a></li>
            </ul>
            <div class="mobile-menu">☰</div>
        </div>
    </nav>

    <!-- Info Bar -->
    <div class="info-bar">
        <span>📍 Bitlis / Güroymak / Girne Mah. Kudüs Cad.</span>
        <span>📞 0552 174 83 13</span>
        <span>🕐 Hafta içi 08:00 - 20:00 | Pazar: Kapalı</span>
    </div>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-content">
            <div class="hero-badge">35 Yıllık Tecrübe</div>
            <h1>MERVE PERDECİLİK</h1>
            <div class="location">📍 Bitlis Güroymak</div>
            <p>Mekanınıza değer katan kaliteli perde çözümleri<br>Ücretsiz ölçü ve montaj hizmeti</p>
            <div>
                <a href="https://wa.me/905521748313" class="btn" target="_blank">WhatsApp'tan Yazın</a>
                <a href="#portfolio" class="btn btn-outline">Yaptıklarımızı Gör</a>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section class="about" id="about">
        <div class="about-content">
            <div class="about-text">
                <h2>35 Yıldır <span>Güroymak'ta</span> Hizmetinizdeyiz</h2>
                <p>1989'dan beri Bitlis Güroymak'ta perde sektöründe hizmet vermekteyiz. Klasik fon perdeden modern zebra perdeye, stor sistemlerden jaluzilere kadar tüm perde türlerinde uzman kadromuzla yanınızdayız.</p>
                
                <div class="experience-badge">
                    <span class="number">35</span>
                    <span>YILLIK<br>TECRÜBE</span>
                </div>
                
                <p>Her bütçeye uygun çözümler sunuyor, mekanınıza en uygun perdeyi birlikte seçiyoruz. Yerinde ölçü alma, ücretsiz montaj ve satış sonrası destek hizmetlerimizle müşteri memnuniyetini ön planda tutuyoruz.</p>
            </div>
            <div class="about-image">
                <!-- Buraya dükkan fotoğrafı eklenecek -->
            </div>
        </div>
    </section>

    <!-- PORTFOLIO SECTION - YAPTIKLARIMIZ -->
    <section class="portfolio" id="portfolio">
        <h2 class="section-title">Yaptıklarımız</h2>
        <p class="section-subtitle">Güroymak ve çevresinde tamamladığımız bazı referans çalışmalarımız</p>
        
        <div class="portfolio-grid">
            <!-- Referans 1 -->
            <div class="portfolio-item">
                <div class="portfolio-placeholder">
                    <strong>Örnek Çalışma 1</strong>
                    Salon Fon Perde<br>
                    Fotoğraf Eklenecek
                </div>
                <!-- Fotoğraf eklendiğinde img tag'i kullanın:
                <img src="FOTO_LINKI" alt="Salon Fon Perde"> -->
                <div class="portfolio-overlay">
                    <div class="portfolio-location">Güroymak Merkez</div>
                    <h3 class="portfolio-title">Salon Fon Perde Uygulaması</h3>
                    <p class="portfolio-desc">Kadife kumaş, çift katlı fon perde uygulaması</p>
                </div>
            </div>

            <!-- Referans 2 -->
            <div class="portfolio-item">
                <div class="portfolio-placeholder">
                    <strong>Örnek Çalışma 2</strong>
                    Zebra Perde<br>
                    Fotoğraf Eklenecek
                </div>
                <!-- Fotoğraf eklendiğinde img tag'i kullanın:
                <img src="FOTO_LINKI" alt="Zebra Perde"> -->
                <div class="portfolio-overlay">
                    <div class="portfolio-location">Güroymak</div>
                    <h3 class="portfolio-title">Modern Zebra Perde</h3>
                    <p class="portfolio-desc">Ofis ve oturma odası için zebra perde çözümü</p>
                </div>
            </div>

            <!-- Referans 3 -->
            <div class="portfolio-item">
                <div class="portfolio-placeholder">
                    <strong>Örnek Çalışma 3</strong>
                    Yatak Odası<br>
                    Fotoğraf Eklenecek
                </div>
                <!-- Fotoğraf eklendiğinde img tag'i kullanın:
                <img src="FOTO_LINKI" alt="Yatak Odası"> -->
                <div class="portfolio-overlay">
                    <div class="portfolio-location">Bitlis</div>
                    <h3 class="portfolio-title">Yatak Odası Blackout</h3>
                    <p class="portfolio-desc">Karartma perde + tül kombinasyonu</p>
                </div>
            </div>

            <!-- Referans 4 -->
            <div class="portfolio-item">
                <div class="portfolio-placeholder">
                    <strong>Örnek Çalışma 4</strong>
                    Mutfak Perdesi<br>
                    Fotoğraf Eklenecek
                </div>
                <!-- Fotoğraf eklendiğinde img tag'i kullanın:
                <img src="FOTO_LINKI" alt="Mutfak Perdesi"> -->
                <div class="portfolio-overlay">
                    <div class="portfolio-location">Güroymak</div>
                    <h3 class="portfolio-title">Mutfak Stor Perde</h3>
                    <p class="portfolio-desc">Desenli stor perde uygulaması</p>
                </div>
            </div>

            <!-- Referans 5 -->
            <div class="portfolio-item">
                <div class="portfolio-placeholder">
                    <strong>Örnek Çalışma 5</strong>
                    Çocuk Odası<br>
                    Fotoğraf Eklenecek
                </div>
                <!-- Fotoğraf eklendiğinde img tag'i kullanın:
                <img src="FOTO_LINKI" alt="Çocuk Odası"> -->
                <div class="portfolio-overlay">
                    <div class="portfolio-location">Güroymak</div>
                    <h3 class="portfolio-title">Çocuk Odası Perdesi</h3>
                    <p class="portfolio-desc">Renkli desenli fon perde</p>
                </div>
            </div>

            <!-- Referans 6 -->
            <div class="portfolio-item">
                <div class="portfolio-placeholder">
                    <strong>Örnek Çalışma 6</strong>
                    İş Yeri / Ofis<br>
                    Fotoğraf Eklenecek
                </div>
                <!-- Fotoğraf eklendiğinde img tag'i kullanın:
                <img src="FOTO_LINKI" alt="İş Yeri"> -->
                <div class="portfolio-overlay">
                    <div class="portfolio-location">Bitlis Merkez</div>
                    <h3 class="portfolio-title">Ofis Jaluzi Uygulaması</h3>
                    <p class="portfolio-desc">Alüminyum jaluzi perde sistemi</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Products Section -->
    <section class="products" id="products">
        <h2 class="section-title">Perde Çeşitlerimiz</h2>
        <p class="section-subtitle">Tüm perde türlerinde uzmanız - Ücretsiz keşif ve ölçü hizmeti</p>
        
        <div class="products-grid">
            <div class="product-card">
                <div class="product-image">
                    <div class="product-placeholder">Fon Perde<br>Fotoğrafı</div>
                </div>
                <div class="product-info">
                    <div class="product-category">Klasik Seri</div>
                    <h3 class="product-title">Fon Perde</h3>
                    <p class="product-desc">Salon ve oturma odaları için klasik ve şık fon perdeler. Geniş kumaş seçenekleri.</p>
                    <a href="https://wa.me/905521748313?text=Merhaba, fon perde hakkında bilgi almak istiyorum" class="whatsapp-btn" target="_blank">
                        📱 WhatsApp'dan Sor
                    </a>
                </div>
            </div>

            <div class="product-card">
                <div class="product-image">
                    <div class="product-placeholder">Zebra Perde<br>Fotoğrafı</div>
                </div>
                <div class="product-info">
                    <div class="product-category">Modern Seri</div>
                    <h3 class="product-title">Zebra Perde</h3>
                    <p class="product-desc">Işık kontrolü sağlayan, modern ve pratik zebra perdeler. Ofis ve ev için ideal.</p>
                    <a href="https://wa.me/905521748313?text=Merhaba, zebra perde hakkında bilgi almak istiyorum" class="whatsapp-btn" target="_blank">
                        📱 WhatsApp'dan Sor
                    </a>
                </div>
            </div>

            <div class="product-card">
                <div class="product-image">
                    <div class="product-placeholder">Stor Perde<br>Fotoğrafı</div>
                </div>
                <div class="product-info">
                    <div class="product-category">Pratik Seri</div>
                    <h3 class="product-title">Stor Perde</h3>
                    <p class="product-desc">Kullanımı kolay, kompakt yapılı stor perdeler. Mutfak ve banyo için uygundur.</p>
                    <a href="https://wa.me/905521748313?text=Merhaba, stor perde hakkında bilgi almak istiyorum" class="whatsapp-btn" target="_blank">
                        📱 WhatsApp'dan Sor
                    </a>
                </div>
            </div>

            <div class="product-card">
                <div class="product-image">
                    <div class="product-placeholder">Tül Perde<br>Fotoğrafı</div>
                </div>
                <div class="product-info">
                    <div class="product-category">Zarif Seri</div>
                    <h3 class="product-title">Tül Perde</h3>
                    <p class="product-desc">Her mekana zarafet katan, hafif ve şık tül perdeler. Çeşitli desen seçenekleri.</p>
                    <a href="https://wa.me/905521748313?text=Merhaba, tül perde hakkında bilgi almak istiyorum" class="whatsapp-btn" target="_blank">
                        📱 WhatsApp'dan Sor
                    </a>
                </div>
            </div>

            <div class="product-card">
                <div class="product-image">
                    <div class="product-placeholder">Jaluzi Perde<br>Fotoğrafı</div>
                </div>
                <div class="product-info">
                    <div class="product-category">Ofis Seri</div>
                    <h3 class="product-title">Jaluzi Perde</h3>
                    <p class="product-desc">Ahşap ve alüminyum jaluzi seçenekleri. Ofis ve modern evler için ideal.</p>
                    <a href="https://wa.me/905521748313?text=Merhaba, jaluzi perde hakkında bilgi almak istiyorum" class="whatsapp-btn" target="_blank">
                        📱 WhatsApp'dan Sor
                    </a>
                </div>
            </div>

            <div class="product-card">
                <div class="product-image">
                    <div class="product-placeholder">Blackout Perde<br>Fotoğrafı</div>
                </div>
                <div class="product-info">
                    <div class="product-category">Karartma Seri</div>
                    <h3 class="product-title">Blackout Perde</h3>
                    <p class="product-desc">Tam karartma özelliği ile yatak odaları için mükemmel çözüm. Güneş ışığını %100 engeller.</p>
                    <a href="https://wa.me/905521748313?text=Merhaba, blackout perde hakkında bilgi almak istiyorum" class="whatsapp-btn" target="_blank">
                        📱 WhatsApp'dan Sor
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- Services -->
    <section class="services" id="services">
        <h2 class="section-title">Hizmetlerimiz</h2>
        <div class="services-grid">
            <div class="service">
                <div class="service-icon">📏</div>
                <h3>Ücretsiz Ölçü</h3>
                <p>Adresinize gelip yerinde ücretsiz ölçü alıyoruz. Doğru ölçü, mükemmel uyum.</p>
            </div>
            <div class="service">
                <div class="service-icon">🔧</div>
                <h3>Ücretsiz Montaj</h3>
                <p>Satın aldığınız tüm perdelerin montajını ücretsiz yapıyoruz.</p>
            </div>
            <div class="service">
                <div class="service-icon">🚚</div>
                <h3>Güroymak İçi Teslimat</h3>
                <p>İlçe sınırları içinde teslimat ve montaj hizmeti.</p>
            </div>
            <div class="service">
                <div class="service-icon">🎨</div>
                <h3>Geniş Kumaş Seçeneği</h3>
                <p>Yüzlerce renk ve desen seçeneği ile her zevke uygun çözümler.</p>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact" id="contact">
        <div class="contact-content">
            <div class="contact-info">
                <h2>Bize <span>Ulaşın</span></h2>
                <p style="margin-bottom: 2rem; color: #aaa;">Size yardımcı olmaktan memnuniyet duyarız. WhatsApp'tan yazabilir veya arayabilirsiniz.</p>
                
                <div class="contact-details">
                    <div class="contact-item">
                        <span class="contact-icon">📍</span>
                        <div class="contact-text">
                            <strong>Adres</strong>
                            Girne Mahallesi<br>Kudüs Caddesi<br>Güroymak / Bitlis
                        </div>
                    </div>
                    
                    <div class="contact-item">
                        <span class="contact-icon">📞</span>
                        <div class="contact-text">
                            <strong>Telefon / WhatsApp</strong>
                            0552 174 83 13
                        </div>
                    </div>
                    
                    <div class="contact-item">
                        <span class="contact-icon">✉️</span>
                        <div class="contact-text">
                            <strong>E-posta</strong>
                            seyitahmettaskin36@gmail.com
                        </div>
                    </div>
                    
                    <div class="contact-item">
                        <span class="contact-icon">🕐</span>
                        <div class="contact-text">
                            <strong>Çalışma Saatleri</strong>
                            Pazartesi - Cumartesi: 08:00 - 20:00<br>
                            <span style="color: #ff6b6b;">Pazar: Kapalı</span>
                        </div>
                    </div>
                </div>

                <a href="https://wa.me/905521748313" class="btn" target="_blank" style="margin-top: 1rem;">
                    Hemen WhatsApp'tan Yazın
                </a>
            </div>
            
            <div class="map-container">
                <div class="map-placeholder">
                    <strong>Google Maps Konumu</strong><br><br>
                    Buraya Google Maps embed kodu eklenebilir<br>
                    veya dükkan fotoğrafı konabilir
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="footer-section">
                <h3>MERVE PERDECİLİK</h3>
                <p>1989'dan beri Bitlis Güroymak'ta kaliteli perde hizmeti sunuyoruz. Müşteri memnuniyeti bizim önceliğimizdir.</p>
            </div>
            <div class="footer-section">
                <h3>Hızlı Linkler</h3>
                <a href="#home">Ana Sayfa</a><br>
                <a href="#portfolio">Yaptıklarımız</a><br>
                <a href="#products">Ürünler</a><br>
                <a href="#services">Hizmetler</a><br>
                <a href="#contact">İletişim</a>
            </div>
            <div class="footer-section">
                <h3>İletişim</h3>
                <p>📍 Girne Mah. Kudüs Cad.<br>Güroymak / Bitlis</p>
                <p>📞 0552 174 83 13</p>
                <p>✉️ seyitahmettaskin36@gmail.com</p>
            </div>
        </div>
        <div class="footer-bottom">
            <p>&copy; 2024 MERVE PERDECİLİK. Tüm Hakları Saklıdır. | 35 Yıllık Tecrübe</p>
        </div>
    </footer>

    <!-- Floating WhatsApp Button -->
    <a href="https://wa.me/905521748313" class="whatsapp-float" target="_blank" title="WhatsApp'tan Yazın">
        💬
    </a>

    <script>
        // Smooth Scroll
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Navbar scroll effect
        window.addEventListener('scroll', () => {
            const nav = document.querySelector('nav');
            if (window.scrollY > 100) {
                nav.style.boxShadow = '0 2px 20px rgba(0,0,0,0.1)';
            } else {
                nav.style.boxShadow = '0 2px 10px rgba(0,0,0,0.05)';
            }
        });
    </script>
</body>
</html>

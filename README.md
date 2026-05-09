# My-site
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <meta name="description" content="Islamic platform with Salah times, Qibla, Quran, and Salafi teachings - Uganda">
    <title>أهل السنة والجماعة - Uganda Islamic Portal</title>
    <link rel="stylesheet" href="css/style.css">
    <link rel="stylesheet" href="css/rtl.css">
    <link rel="stylesheet" href="css/responsive.css">
    <link href="https://fonts.googleapis.com/css2?family=Noto+Naskh+Arabic:wght@400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
</head>
<body>
    <!-- Header / Navigation -->
    <nav class="navbar">
        <div class="container">
            <div class="nav-brand">
                <img src="assets/images/logo.png" alt="Logo" class="logo">
                <span class="brand-text">أهل السنة والجماعة - أوغندا</span>
            </div>
            <button class="mobile-menu-btn" id="mobileMenuBtn">
                <i class="fas fa-bars"></i>
            </button>
            <ul class="nav-menu" id="navMenu">
                <li><a href="#home" class="active"><i class="fas fa-home"></i> الرئيسية</a></li>
                <li><a href="#prayer"><i class="fas fa-mosque"></i> أوقات الصلاة</a></li>
                <li><a href="#qibla"><i class="fas fa-compass"></i> القبلة</a></li>
                <li><a href="pages/quran.html"><i class="fas fa-quran"></i> القرآن</a></li>
                <li><a href="#library"><i class="fas fa-book"></i> المكتبة</a></li>
                <li><a href="#sermons"><i class="fas fa-chalkboard-teacher"></i> الدروس</a></li>
                <li><a href="pages/live.html"><i class="fas fa-video"></i> بث مباشر</a></li>
                <li><a href="pages/scholars.html"><i class="fas fa-users"></i> العلماء</a></li>
            </ul>
            <div class="nav-controls">
                <button id="themeToggle" class="theme-btn"><i class="fas fa-moon"></i></button>
                <select id="languageSelect" class="language-select">
                    <option value="ar">العربية</option>
                    <option value="en">English</option>
                    <option value="lg">Luganda</option>
                    <option value="sw">Kiswahili</option>
                </select>
            </div>
        </div>
    </nav>

    <!-- Home Section -->
    <section id="home" class="hero">
        <div class="hero-overlay"></div>
        <div class="container">
            <div class="hero-content">
                <h1 class="hero-title">مرحباً بكم في منصة أهل السنة والجماعة</h1>
                <p class="hero-subtitle">أوقات الصلاة، القبلة، القرآن، والدروس السلفية - أوغندا</p>
                <div class="quick-actions">
                    <a href="#prayer" class="quick-btn"><i class="fas fa-clock"></i> أوقات الصلاة</a>
                    <a href="#qibla" class="quick-btn"><i class="fas fa-compass"></i> اتجاه القبلة</a>
                    <a href="pages/quran.html" class="quick-btn"><i class="fas fa-quran"></i> القرآن الكريم</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Hijri & Current Info -->
    <div class="info-bar">
        <div class="container">
            <div class="info-grid">
                <div class="info-card">
                    <i class="fas fa-calendar-alt"></i>
                    <span id="hijriDate">جاري التحميل...</span>
                </div>
                <div class="info-card">
                    <i class="fas fa-globe"></i>
                    <span id="currentLocation">أوغندا</span>
                </div>
                <div class="info-card">
                    <i class="fas fa-mosque"></i>
                    <span>أهل السنة والجماعة</span>
                </div>
            </div>
        </div>
    </div>

    <!-- Prayer Times Section -->
    <section id="prayer" class="section prayer-section">
        <div class="container">
            <div class="section-header">
                <h2><i class="fas fa-mosque"></i> أوقات الصلاة</h2>
                <p>صلوا كما رأيتموني أصلي</p>
            </div>
            <div class="location-controls">
                <button id="useMyLocation" class="location-btn"><i class="fas fa-location-dot"></i> استخدام موقعي</button>
                <select id="citySelect" class="city-select">
                    <option value="kampala">كمبالا</option>
                    <option value="jinja">جينجا</option>
                    <option value="mbale">مبالي</option>
                    <option value="gulu">غولو</option>
                    <option value="mbarara">مبارارا</option>
                </select>
            </div>
            <div class="next-prayer-card">
                <h3>الصلاة القادمة</h3>
                <div class="next-prayer-info">
                    <span id="nextPrayerName">الفجر</span>
                    <span id="nextPrayerTime">--:--</span>
                </div>
                <div class="countdown" id="prayerCountdown"></div>
            </div>
            <div class="prayer-times-grid" id="prayerTimes">
                <div class="prayer-card">
                    <div class="prayer-icon"><i class="fas fa-cloud-moon"></i></div>
                    <div class="prayer-name">الفجر</div>
                    <div class="prayer-time" id="fajrTime">--:--</div>
                </div>
                <div class="prayer-card">
                    <div class="prayer-icon"><i class="fas fa-sun"></i></div>
                    <div class="prayer-name">الشروق</div>
                    <div class="prayer-time" id="sunriseTime">--:--</div>
                </div>
                <div class="prayer-card">
                    <div class="prayer-icon"><i class="fas fa-sun"></i></div>
                    <div class="prayer-name">الظهر</div>
                    <div class="prayer-time" id="dhuhrTime">--:--</div>
                </div>
                <div class="prayer-card">
                    <div class="prayer-icon"><i class="fas fa-sun"></i></div>
                    <div class="prayer-name">العصر</div>
                    <div class="prayer-time" id="asrTime">--:--</div>
                </div>
                <div class="prayer-card">
                    <div class="prayer-icon"><i class="fas fa-moon"></i></div>
                    <div class="prayer-name">المغرب</div>
                    <div class="prayer-time" id="maghribTime">--:--</div>
                </div>
                <div class="prayer-card">
                    <div class="prayer-icon"><i class="fas fa-night-semi"></i></div>
                    <div class="prayer-name">العشاء</div>
                    <div class="prayer-time" id="ishaTime">--:--</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Qibla Section -->
    <section id="qibla" class="section qibla-section">
        <div class="container">
            <div class="section-header">
                <h2><i class="fas fa-compass"></i> اتجاه القبلة</h2>
                <p>وجه وجهك شطر المسجد الحرام</p>
            </div>
            <div class="qibla-container">
                <div class="compass-container">
                    <canvas id="compassCanvas" width="300" height="300"></canvas>
                    <div class="compass-needle">
                        <i class="fas fa-location-arrow"></i>
                    </div>
                </div>
                <div class="qibla-info">
                    <div class="qibla-degree">
                        <span>اتجاه القبلة:</span>
                        <span id="qiblaDirection">--°</span>
                    </div>
                    <div class="qibla-status">
                        <span id="qiblaStatus">جاري حساب الاتجاه...</span>
                    </div>
                    <button id="calibrateQibla" class="calibrate-btn"><i class="fas fa-sync-alt"></i> معايرة</button>
                </div>
                <div class="qibla-description">
                    <p>القبلة هي الكعبة المشرفة في مكة المكرمة</p>
                    <small>اتجه نحو ${getQiblaDirection()}° من الشمال</small>
                </div>
            </div>
        </div>
    </section>

    <!-- Ayah of the Day -->
    <div class="ayah-card">
        <div class="container">
            <div class="ayah-content">
                <i class="fas fa-quran quran-icon"></i>
                <div>
                    <p class="ayah-text" id="ayahText">جاري تحميل آية اليوم...</p>
                    <p class="ayah-reference" id="ayahReference"></p>
                </div>
                <button id="playAyahAudio" class="audio-btn"><i class="fas fa-volume-up"></i></button>
            </div>
        </div>
    </div>

    <!-- Library Section -->
    <section id="library" class="section library-section">
        <div class="container">
            <div class="section-header">
                <h2><i class="fas fa-book"></i> المكتبة الإسلامية</h2>
                <p>كتب عقيدة، فقه، حديث، وتفسير على منهج السلف الصالح</p>
            </div>
            <div class="category-tabs" id="bookCategories">
                <button class="category-btn active" data-category="aqeedah">العقيدة</button>
                <button class="category-btn" data-category="fiqh">الفقه</button>
                <button class="category-btn" data-category="tafsir">التفسير</button>
                <button class="category-btn" data-category="hadith">الحديث</button>
            </div>
            <div class="books-grid" id="booksGrid">
                <!-- Books loaded dynamically -->
            </div>
        </div>
    </section>

    <!-- Sermons Section -->
    <section id="sermons" class="section sermons-section">
        <div class="container">
            <div class="section-header">
                <h2><i class="fas fa-chalkboard-teacher"></i> الدروس والمحاضرات</h2>
                <p>دروس أسبوعية وخطب الجمعة من علماء أوغندا</p>
            </div>
            <div class="sermons-filter">
                <select id="scholarFilter">
                    <option value="all">جميع العلماء</option>
                    <option value="hassan">الشيخ حسن كالوما</option>
                    <option value="muhammad">الشيخ محمد لوغولوبي</option>
                    <option value="mustafa">الشيخ مصطفى موينجو</option>
                    <option value="shafik">الشيخ شفيق مافو</option>
                </select>
                <select id="languageFilter">
                    <option value="all">جميع اللغات</option>
                    <option value="ar">العربية</option>
                    <option value="lg">Luganda</option>
                    <option value="en">English</option>
                    <option value="sw">Kiswahili</option>
                </select>
            </div>
            <div class="sermons-list" id="sermonsList">
                <!-- Sermons loaded dynamically -->
            </div>
        </div>
    </section>

    <!-- Live Stream Preview -->
    <section class="live-preview">
        <div class="container">
            <div class="live-banner">
                <div class="live-indicator">
                    <span class="pulse"></span>
                    <span>بث مباشر</span>
                </div>
                <h3>المسجد الحرام - مكة المكرمة</h3>
                <p>شاهد البث المباشر للحرم المكي الشريف</p>
                <a href="pages/live.html" class="watch-live-btn">
                    <i class="fas fa-play"></i> مشاهدة البث المباشر
                </a>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="footer">
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h3>عن المنصة</h3>
                    <p>منصة إسلامية سلفية تهدف لنشر العلم الشرعي على منهج أهل السنة والجماعة في أوغندا والعالم</p>
                </div>
                <div class="footer-section">
                    <h3>روابط مهمة</h3>
                    <ul>
                        <li><a href="#prayer">أوقات الصلاة</a></li>
                        <li><a href="#qibla">القبلة</a></li>
                        <li><a href="pages/quran.html">القرآن الكريم</a></li>
                        <li><a href="pages/scholars.html">علماء أوغندا</a></li>
                    </ul>
                </div>
                <div class="footer-section">
                    <h3>تواصل معنا</h3>
                    <div class="social-links">
                        <a href="#" target="_blank"><i class="fab fa-telegram"></i></a>
                        <a href="#" target="_blank"><i class="fab fa-whatsapp"></i></a>
                        <a href="#" target="_blank"><i class="fab fa-facebook"></i></a>
                        <a href="#" target="_blank"><i class="fab fa-youtube"></i></a>
                    </div>
                </div>
            </div>
            <div class="footer-bottom">
                <p>&copy; 2024 أهل السنة والجماعة - أوغندا. جميع الحقوق محفوظة</p>
            </div>
        </div>
    </footer>

    <script src="js/main.js"></script>
    <script src="js/prayer.js"></script>
    <script src="js/qibla.js"></script>
    <script src="js/quran.js"></script>
    <script src="js/scholars.js"></script>
</body>
</html>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

:root {
    --primary-color: #0A4D3C;
    --primary-dark: #06382C;
    --primary-light: #0D6B52;
    --accent-color: #D4AF37;
    --accent-dark: #B8960E;
    --text-light: #FFFFFF;
    --text-dark: #333333;
    --text-gray: #666666;
    --bg-light: #F5F5F5;
    --bg-dark: #0F1C17;
    --card-bg: #FFFFFF;
    --card-bg-dark: #1A2A24;
    --shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
    --shadow-hover: 0 8px 15px rgba(0, 0, 0, 0.2);
    --transition: all 0.3s ease;
}

body {
    font-family: 'Noto Naskh Arabic', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
    background-color: var(--bg-light);
    color: var(--text-dark);
    transition: var(--transition);
    line-height: 1.6;
}

body.dark-mode {
    background-color: var(--bg-dark);
    color: var(--text-light);
}

.container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
}

/* Navigation */
.navbar {
    background: linear-gradient(135deg, var(--primary-color), var(--primary-dark));
    box-shadow: var(--shadow);
    position: fixed;
    width: 100%;
    top: 0;
    z-index: 1000;
    padding: 15px 0;
}

.navbar .container {
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.nav-brand {
    display: flex;
    align-items: center;
    gap: 10px;
}

.logo {
    width: 40px;
    height: 40px;
    border-radius: 50%;
}

.brand-text {
    color: var(--text-light);
    font-size: 1.2rem;
    font-weight: bold;
}

.nav-menu {
    display: flex;
    list-style: none;
    gap: 25px;
}

.nav-menu a {
    color: var(--text-light);
    text-decoration: none;
    font-size: 1rem;
    transition: var(--transition);
    padding: 5px 10px;
    border-radius: 5px;
}

.nav-menu a:hover, .nav-menu a.active {
    color: var(--accent-color);
    background: rgba(255, 255, 255, 0.1);
}

.nav-controls {
    display: flex;
    gap: 10px;
}

.theme-btn, .language-select {
    background: rgba(255, 255, 255, 0.2);
    border: none;
    padding: 8px 12px;
    border-radius: 8px;
    color: white;
    cursor: pointer;
    transition: var(--transition);
}

.theme-btn:hover {
    background: rgba(255, 255, 255, 0.3);
}

.language-select {
    background: rgba(255, 255, 255, 0.2);
    color: white;
}

.mobile-menu-btn {
    display: none;
    background: none;
    border: none;
    color: white;
    font-size: 24px;
    cursor: pointer;
}

/* Hero Section */
.hero {
    background: url('../assets/images/kaaba-bg.jpg') center/cover fixed;
    min-height: 100vh;
    display: flex;
    align-items: center;
    position: relative;
    margin-top: 70px;
}

.hero-overlay {
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background: linear-gradient(135deg, rgba(10, 77, 60, 0.9), rgba(6, 56, 44, 0.95));
}

.hero-content {
    position: relative;
    z-index: 2;
    text-align: center;
    color: white;
}

.hero-title {
    font-size: 3rem;
    margin-bottom: 20px;
    animation: fadeInUp 1s ease;
}

.hero-subtitle {
    font-size: 1.3rem;
    margin-bottom: 30px;
    opacity: 0.9;
}

.quick-actions {
    display: flex;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
}

.quick-btn {
    background: var(--accent-color);
    color: var(--primary-dark);
    padding: 12px 30px;
    border-radius: 50px;
    text-decoration: none;
    font-weight: bold;
    transition: var(--transition);
    display: inline-flex;
    align-items: center;
    gap: 10px;
}

.quick-btn:hover {
    background: var(--accent-dark);
    transform: translateY(-3px);
    box-shadow: var(--shadow-hover);
}

/* Info Bar */
.info-bar {
    background: var(--primary-color);
    padding: 15px 0;
    position: sticky;
    top: 70px;
    z-index: 999;
}

.info-grid {
    display: flex;
    justify-content: space-around;
    flex-wrap: wrap;
    gap: 20px;
}

.info-card {
    display: flex;
    align-items: center;
    gap: 10px;
    color: white;
}

.info-card i {
    font-size: 20px;
    color: var(--accent-color);
}

/* Sections */
.section {
    padding: 80px 0;
}

.section-header {
    text-align: center;
    margin-bottom: 50px;
}

.section-header h2 {
    font-size: 2.5rem;
    color: var(--primary-color);
    margin-bottom: 10px;
}

.section-header h2 i {
    margin-left: 10px;
    color: var(--accent-color);
}

body.dark-mode .section-header h2 {
    color: var(--accent-color);
}

.section-header p {
    color: var(--text-gray);
    font-size: 1.1rem;
}

/* Prayer Times */
.location-controls {
    display: flex;
    justify-content: center;
    gap: 15px;
    margin-bottom: 30px;
    flex-wrap: wrap;
}

.location-btn, .city-select {
    padding: 10px 20px;
    border-radius: 8px;
    border: 2px solid var(--primary-color);
    background: white;
    cursor: pointer;
    transition: var(--transition);
}

.location-btn {
    background: var(--primary-color);
    color: white;
}

.location-btn:hover {
    background: var(--primary-dark);
}

.next-prayer-card {
    background: linear-gradient(135deg, var(--primary-color), var(--primary-light));
    border-radius: 20px;
    padding: 30px;
    text-align: center;
    margin-bottom: 40px;
    color: white;
}

.next-prayer-info {
    font-size: 2rem;
    margin: 20px 0;
    display: flex;
    justify-content: center;
    gap: 20px;
}

.countdown {
    font-size: 1.5rem;
    font-family: monospace;
    letter-spacing: 2px;
}

.prayer-times-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
    gap: 20px;
}

.prayer-card {
    background: white;
    border-radius: 15px;
    padding: 20px;
    text-align: center;
    transition: var(--transition);
    box-shadow: var(--shadow);
}

body.dark-mode .prayer-card {
    background: var(--card-bg-dark);
}

.prayer-card:hover {
    transform: translateY(-5px);
    box-shadow: var(--shadow-hover);
}

.prayer-icon {
    font-size: 30px;
    color: var(--primary-color);
    margin-bottom: 10px;
}

.prayer-name {
    font-weight: bold;
    margin-bottom: 5px;
    color: var(--primary-color);
}

.prayer-time {
    font-size: 1.3rem;
    font-weight: bold;
}

/* Qibla Section */
.qibla-container {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 30px;
}

.compass-container {
    position: relative;
    width: 300px;
    height: 300px;
}

#compassCanvas {
    width: 100%;
    height: 100%;
}

.compass-needle {
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    font-size: 40px;
    color: red;
    z-index: 10;
}

.qibla-info {
    text-align: center;
}

.qibla-degree {
    font-size: 1.5rem;
    margin-bottom: 10px;
}

.qibla-degree span:first-child {
    color: var(--text-gray);
}

.qibla-degree span:last-child {
    color: var(--accent-color);
    font-weight: bold;
}

.calibrate-btn {
    background: var(--primary-color);
    color: white;
    border: none;
    padding: 10px 20px;
    border-radius: 8px;
    cursor: pointer;
    margin-top: 10px;
}

/* Ayah Card */
.ayah-card {
    background: linear-gradient(135deg, var(--accent-color), var(--accent-dark));
    padding: 30px 0;
}

.ayah-content {
    display: flex;
    align-items: center;
    gap: 20px;
    color: white;
}

.quran-icon {
    font-size: 50px;
}

.ayah-text {
    font-size: 1.3rem;
    line-height: 1.8;
    margin-bottom: 10px;
}

.ayah-reference {
    opacity: 0.9;
}

.audio-btn {
    background: rgba(255, 255, 255, 0.2);
    border: none;
    padding: 15px;
    border-radius: 50%;
    cursor: pointer;
    color: white;
    transition: var(--transition);
}

.audio-btn:hover {
    background: rgba(255, 255, 255, 0.3);
    transform: scale(1.1);
}

/* Books Grid */
.category-tabs {
    display: flex;
    justify-content: center;
    gap: 10px;
    margin-bottom: 30px;
    flex-wrap: wrap;
}

.category-btn {
    background: transparent;
    border: 2px solid var(--primary-color);
    padding: 10px 25px;
    border-radius: 30px;
    cursor: pointer;
    transition: var(--transition);
    color: var(--primary-color);
    font-weight: bold;
}

.category-btn.active, .category-btn:hover {
    background: var(--primary-color);
    color: white;
}

.books-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
    gap: 25px;
}

.book-card {
    background: white;
    border-radius: 15px;
    overflow: hidden;
    box-shadow: var(--shadow);
    transition: var(--transition);
}

body.dark-mode .book-card {
    background: var(--card-bg-dark);
}

.book-card:hover {
    transform: translateY(-5px);
    box-shadow: var(--shadow-hover);
}

.book-cover {
    background: var(--primary-color);
    height: 150px;
    display: flex;
    align-items: center;
    justify-content: center;
    color: white;
    font-size: 50px;
}

.book-info {
    padding: 15px;
}

.book-title {
    font-size: 1.1rem;
    font-weight: bold;
    margin-bottom: 5px;
}

.book-author {
    color: var(--text-gray);
    font-size: 0.9rem;
    margin-bottom: 10px;
}

.book-read-btn {
    background: var(--accent-color);
    color: var(--primary-dark);
    border: none;
    padding: 8px 15px;
    border-radius: 5px;
    cursor: pointer;
    width: 100%;
    font-weight: bold;
}

/* Sermons List */
.sermons-filter {
    display: flex;
    justify-content: center;
    gap: 15px;
    margin-bottom: 30px;
    flex-wrap: wrap;
}

.sermons-filter select {
    padding: 10px 20px;
    border-radius: 8px;
    border: 2px solid var(--primary-color);
    background: white;
    cursor: pointer;
}

.sermon-item {
    background: white;
    border-radius: 15px;
    padding: 20px;
    margin-bottom: 15px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    box-shadow: var(--shadow);
}

body.dark-mode .sermon-item {
    background: var(--card-bg-dark);
}

.sermon-info h4 {
    font-size: 1.1rem;
    margin-bottom: 5px;
}

.sermon-info p {
    color: var(--text-gray);
    font-size: 0.9rem;
}

.sermon-meta {
    display: flex;
    gap: 10px;
    margin-top: 5px;
}

.sermon-meta span {
    background: rgba(10, 77, 60, 0.1);
    padding: 2px 8px;
    border-radius: 5px;
    font-size: 0.8rem;
}

.play-sermon {
    background: var(--primary-color);
    border: none;
    width: 40px;
    height: 40px;
    border-radius: 50%;
    cursor: pointer;
    transition: var(--transition);
}

.play-sermon:hover {
    transform: scale(1.1);
}

/* Live Preview */
.live-preview {
    padding: 60px 0;
    background: linear-gradient(135deg, var(--primary-dark), var(--primary-color));
}

.live-banner {
    text-align: center;
    color: white;
}

.live-indicator {
    display: inline-flex;
    align-items: center;
    gap: 10px;
    background: rgba(255, 255, 255, 0.2);
    padding: 5px 15px;
    border-radius: 50px;
    margin-bottom: 20px;
}

.pulse {
    width: 10px;
    height: 10px;
    background: red;
    border-radius: 50%;
    animation: pulse 1.5s infinite;
}

.watch-live-btn {
    display: inline-block;
    background: var(--accent-color);
    color: var(--primary-dark);
    padding: 15px 40px;
    border-radius: 50px;
    text-decoration: none;
    font-weight: bold;
    margin-top: 20px;
    transition: var(--transition);
}

.watch-live-btn:hover {
    transform: translateY(-3px);
    box-shadow: var(--shadow-hover);
}

/* Footer */
.footer {
    background: var(--primary-dark);
    color: white;
    padding: 50px 0 20px;
}

.footer-content {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 30px;
    margin-bottom: 30px;
}

.footer-section h3 {
    margin-bottom: 15px;
    color: var(--accent-color);
}

.footer-section ul {
    list-style: none;
}

.footer-section ul li {
    margin-bottom: 10px;
}

.footer-section ul li a {
    color: white;
    text-decoration: none;
    transition: var(--transition);
}

.footer-section ul li a:hover {
    color: var(--accent-color);
}

.social-links {
    display: flex;
    gap: 15px;
}

.social-links a {
    color: white;
    font-size: 24px;
    transition: var(--transition);
}

.social-links a:hover {
    color: var(--accent-color);
    transform: translateY(-3px);
}

.footer-bottom {
    text-align: center;
    padding-top: 20px;
    border-top: 1px solid rgba(255, 255, 255, 0.1);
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

@keyframes pulse {
    0% {
        transform: scale(1);
        opacity: 1;
    }
    100% {
        transform: scale(2);
        opacity: 0;
    }
}

/* Responsive */
@media (max-width: 768px) {
    .mobile-menu-btn {
        display: block;
    }
    
    .nav-menu {
        display: none;
        position: absolute;
        top: 100%;
        left: 0;
        right: 0;
        background: var(--primary-color);
        flex-direction: column;
        padding: 20px;
        text-align: center;
    }
    
    .nav-menu.active {
        display: flex;
    }
    
    .hero-title {
        font-size: 2rem;
    }
    
    .hero-subtitle {
        font-size: 1rem;
    }
    
    .quick-actions {
        flex-direction: column;
        align-items: center;
    }
    
    .section-header h2 {
        font-size: 1.8rem;
    }
    
    .prayer-times-grid {
        grid-template-columns: repeat(2, 1fr);
    }
    
    .ayah-content {
        flex-direction: column;
        text-align: center;
    }
    
    .sermon-item {
        flex-direction: column;
        text-align: center;
        gap: 15px;
    }
}
// Prayer Times API Integration
class PrayerManager {
    constructor() {
        this.prayerTimes = {};
        this.userLocation = { lat: 0.3136, lon: 32.5811 }; // Default Kampala
        this.cities = {
            kampala: { name: 'كمبالا', lat: 0.3136, lon: 32.5811 },
            jinja: { name: 'جينجا', lat: 0.4245, lon: 33.2042 },
            mbale: { name: 'مبالي', lat: 1.0681, lon: 34.1810 },
            gulu: { name: 'غولو', lat: 2.7724, lon: 32.2887 },
            mbarara: { name: 'مبارارا', lat: -0.6072, lon: 30.6545 }
        };
    }
    
    async fetchPrayerTimes(lat, lon) {
        const url = `https://api.aladhan.com/v1/timings/${this.getCurrentDate()}?latitude=${lat}&longitude=${lon}&method=3`;
        
        try {
            const response = await fetch(url);
            const data = await response.json();
            this.prayerTimes = data.data.timings;
            this.updateUI();
            this.calculateNextPrayer();
            return this.prayerTimes;
        } catch (error) {
            console.error('Error fetching prayer times:', error);
            this.showFallbackTimes();
        }
    }
    
    getCurrentDate() {
        const today = new Date();
        return `${today.getFullYear()}-${String(today.getMonth() + 1).padStart(2, '0')}-${String(today.getDate()).padStart(2, '0')}`;
    }
    
    updateUI() {
        document.getElementById('fajrTime').textContent = this.prayerTimes.Fajr;
        document.getElementById('sunriseTime').textContent = this.prayerTimes.Sunrise;
        document.getElementById('dhuhrTime').textContent = this.prayerTimes.Dhuhr;
        document.getElementById('asrTime').textContent = this.prayerTimes.Asr;
        document.getElementById('maghribTime').textContent = this.prayerTimes.Maghrib;
        document.getElementById('ishaTime').textContent = this.prayerTimes.Isha;
    }
    
    calculateNextPrayer() {
        const now = new Date();
        const currentTime = `${String(now.getHours()).padStart(2, '0')}:${String(now.getMinutes()).padStart(2, '0')}`;
        
        const prayers = [
            { name: 'الفجر', time: this.prayerTimes.Fajr },
            { name: 'الظهر', time: this.prayerTimes.Dhuhr },
            { name: 'العصر', time: this.prayerTimes.Asr },
            { name: 'المغرب', time: this.prayerTimes.Maghrib },
            { name: 'العشاء', time: this.prayerTimes.Isha }
        ];
        
        let nextPrayer = null;
        for (let prayer of prayers) {
            if (prayer.time > currentTime) {
                nextPrayer = prayer;
                break;
            }
        }
        
        if (!nextPrayer) {
            nextPrayer = prayers[0]; // Next day's Fajr
        }
        
        document.getElementById('nextPrayerName').textContent = nextPrayer.name;
        document.getElementById('nextPrayerTime').textContent = nextPrayer.time;
        this.startCountdown(nextPrayer.time);
    }
    
    startCountdown(targetTime) {
        const updateCountdown = () => {
            const now = new Date();
            const [hours, minutes] = targetTime.split(':');
            let target = new Date();
            target.setHours(parseInt(hours), parseInt(minutes), 0);
            
            if (target < now) {
                target.setDate(target.getDate() + 1);
            }
            
            const diff = target - now;
            const hoursLeft = Math.floor(diff / (1000 * 60 * 60));
            const minutesLeft = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60));
            const secondsLeft = Math.floor((diff % (1000 * 60)) / 1000);
            
            document.getElementById('prayerCountdown').textContent = 
                `${String(hoursLeft).padStart(2, '0')}:${String(minutesLeft).padStart(2, '0')}:${String(secondsLeft).padStart(2, '0')}`;
        };
        
        updateCountdown();
        setInterval(updateCountdown, 1000);
    }
    
    showFallbackTimes() {
        // Fallback times for Uganda
        const fallback = {
            Fajr: '05:30',
            Sunrise: '06:45',
            Dhuhr: '12:55',
            Asr: '16:15',
            Maghrib: '18:55',
            Isha: '20:10'
        };
        this.prayerTimes = fallback;
        this.updateUI();
    }
    
    async getUserLocation() {
        if (navigator.geolocation) {
            navigator.geolocation.getCurrentPosition(
                (position) => {
                    this.userLocation = {
                        lat: position.coords.latitude,
                        lon: position.coords.longitude
                    };
                    this.fetchPrayerTimes(this.userLocation.lat, this.userLocation.lon);
                    document.getElementById('currentLocation').textContent = 'موقعي الحالي';
                },
                (error) => {
                    console.error('Location error:', error);
                    this.fetchPrayerTimes(0.3136, 32.5811);
                }
            );
        } else {
            this.fetchPrayerTimes(0.3136, 32.5811);
        }
    }
}

// Initialize Prayer Manager
const prayerManager = new PrayerManager();

// Event Listeners
document.getElementById('useMyLocation')?.addEventListener('click', () => {
    prayerManager.getUserLocation();
});

document.getElementById('citySelect')?.addEventListener('change', (e) => {
    const city = prayerManager.cities[e.target.value];
    if (city) {
        prayerManager.fetchPrayerTimes(city.lat, city.lon);
        document.getElementById('currentLocation').textContent = city.name;
    }
});

// Initial load
window.addEventListener('load', () => {
    prayerManager.getUserLocation();
});
class QuranManager {
    constructor() {
        this.apiUrl = 'https://api.alquran.cloud/v1';
        this.currentAyah = null;
        this.surahs = [];
    }
    
    async getAyahOfDay() {
        try {
            const totalAyahs = 6236;
            const randomAyah = Math.floor(Math.random() * totalAyahs) + 1;
            
            const response = await fetch(`${this.apiUrl}/ayah/${randomAyah}/editions/quran-uthmani,en.sahih`);
            const data = await response.json();
            
            if (data.data) {
                const ayahData = data.data[0];
                this.currentAyah = ayahData;
                
                document.getElementById('ayahText').innerHTML = ayahData.text;
                if (data.data[1]) {
                    document.getElementById('ayahReference').innerHTML = `${data.data[1].surah.name}:${ayahData.numberInSurah}`;
                }
            }
        } catch (error) {
            console.error('Error fetching ayah:', error);
            document.getElementById('ayahText').innerHTML = 'إنا أنزلناه في ليلة القدر';
            document.getElementById('ayahReference').innerHTML = 'سورة القدر: 1';
        }
    }
    
    async playAyahAudio() {
        if (this.currentAyah && this.currentAyah.number) {
            const audioUrl = `https://cdn.islamic.network/quran/audio/128/ar.alafasy/${this.currentAyah.number}.mp3`;
            const audio = new Audio(audioUrl);
            audio.play().catch(e => console.error('Audio play error:', e));
        }
    }
    
    async loadSurahs() {
        try {
            const response = await fetch(`${this.apiUrl}/surah`);
            const data = await response.json();
            this.surahs = data.data;
            this.displaySurahs();
        } catch (error) {
            console.error('Error loading surahs:', error);
        }
    }
    
    displaySurahs() {
        const surahList = document.getElementById('surahList');
        if (!surahList) return;
        
        surahList.innerHTML = '';
        this.surahs.forEach(surah => {
            const surahCard = document.createElement('div');
            surahCard.className = 'surah-card';
            surahCard.innerHTML = `
                <div class="surah-number">${surah.number}</div>
                <div class="surah-name">${surah.name}</div>
                <div class="surah-name-arabic">${surah.englishName}</div>
                <div class="surah-info">${surah.numberOfAyahs} آيات</div>
                <button class="read-surah-btn" data-surah="${surah.number}">قراءة</button>
            `;
            surahList.appendChild(surahCard);
        });
        
        // Add event listeners
        document.querySelectorAll('.read-surah-btn').forEach(btn => {
            btn.addEventListener('click', (e) => {
                const surahNum = e.target.dataset.surah;
                this.openSurahReader(surahNum);
            });
        });
    }
    
    async openSurahReader(surahNumber) {
        try {
            const response = await fetch(`${this.apiUrl}/surah/${surahNumber}/editions/quran-uthmani,en.sahih`);
            const data = await response.json();
            
            if (data.data) {
                this.showReaderModal(data.data);
            }
        } catch (error) {
            console.error('Error opening surah:', error);
        }
    }
    
    showReaderModal(surahData) {
        const modal = document.createElement('div');
        modal.className = 'quran-modal';
        modal.innerHTML = `
            <div class="modal-content">
                <div class="modal-header">
                    <h2>${surahData[0].surah.name}</h2>
                    <button class="close-modal">&times;</button>
                </div>
                <div class="modal-body">
                    ${surahData[0].ayahs.map((ayah, index) => `
                        <div class="ayah-container">
                            <div class="ayah-arabic">${ayah.text}</div>
                            <div class="ayah-translation">${surahData[1]?.ayahs[index]?.text || ''}</div>
                            <div class="ayah-number">${ayah.numberInSurah}</div>
                        </div>
                    `).join('')}
                </div>
            </div>
        `;
        
        document.body.appendChild(modal);
        
        modal.querySelector('.close-modal').addEventListener('click', () => {
            modal.remove();
        });
    }
}

const quranManager = new QuranManager();

// Initialize Quran features
window.addEventListener('load', () => {
    quranManager.getAyahOfDay();
    if (document.getElementById('surahList')) {
        quranManager.loadSurahs();
    }
});

document.getElementById('playAyahAudio')?.addEventListener('click', () => {
    quranManager.playAyahAudio();
});
// Ugandan Salafi Scholars Data
const ugandanScholars = [
    {
        id: 'hassan',
        name: 'Sheikh Hassan Kaluuma',
        nameAr: 'الشيخ حسن كالوما',
        bio: 'من كبار علماء السلفية في أوغندا، مدير مركز منهج السلف الصالح',
        image: 'assets/images/scholars/hassan.jpg',
        specialties: ['العقيدة', 'التوحيد', 'الفقه'],
        lectures: [
            { title: 'شرح كتاب التوحيد', duration: '45:00', audio: 'assets/audio/hassan/tawheed.mp3', language: 'lg' },
            { title: 'أهمية اتباع السنة', duration: '32:00', audio: 'assets/audio/hassan/sunnah.mp3', language: 'ar' },
            { title: 'محاربة البدع', duration: '55:00', audio: 'assets/audio/hassan/bidah.mp3', language: 'lg' }
        ]
    },
    {
        id: 'muhammad',
        name: 'Sheikh Muhammad Lugoloobi',
        nameAr: 'الشيخ محمد لوغولوبي',
        bio: 'مدرس في مسجد التوحيد - كمبالا، متخصص في الحديث وعلومه',
        image: 'assets/images/scholars/lugoloobi.jpg',
        specialties: ['الحديث', 'المنهج', 'التفسير'],
        lectures: [
            { title: 'الأربعون النووية', duration: '60:00', audio: 'assets/audio/lugoloobi/nawawi.mp3', language: 'en' },
            { title: 'الرد على المبتدعة', duration: '55:00', audio: 'assets/audio/lugoloobi/refutations.mp3', language: 'lg' }
        ]
    },
    {
        id: 'mustafa',
        name: 'Sheikh Mustafah Muyingo',
        nameAr: 'الشيخ مصطفى موينجو',
        bio: 'داعية معروف في شرق أوغندا، يلقي دروساً أسبوعية في التوحيد والفقه',
        image: 'assets/images/scholars/mustafa.jpg',
        specialties: ['الدعوة', 'الفقه', 'السيرة'],
        lectures: [
            { title: 'سيرة النبي ﷺ', duration: '50:00', audio: 'assets/audio/mustafa/seerah.mp3', language: 'lg' },
            { title: 'فقه الصلاة', duration: '40:00', audio: 'assets/audio/mustafa/prayer.mp3', language: 'ar' }
        ]
    },
    {
        id: 'shafik',
        name: 'Sheikh Shafik Mafo',
        nameAr: 'الشيخ شفيق مافو',
        bio: 'إمام وخطيب في مسجد السنة - جينجا، متخصص في التفسير وعلوم القرآن',
        image: 'assets/images/scholars/shafik.jpg',
        specialties: ['التفسير', 'علوم القرآن', 'الوعظ'],
        lectures: [
            { title: 'تفسير سورة الفاتحة', duration: '35:00', audio: 'assets/audio/shafik/fatiha.mp3', language: 'ar' },
            { title: 'فضل القرآن', duration: '28:00', audio: 'assets/audio/shafik/quran.mp3', language: 'en' }
        ]
    }
];

// Books Data
const booksData = {
    aqeedah: [
        { title: 'كتاب التوحيد', author: 'محمد بن عبد الوهاب', pdf: 'assets/pdfs/tawheed.pdf', description: 'شرح كتاب التوحيد' },
        { title: 'العقيدة الواسطية', author: 'ابن تيمية', pdf: 'assets/pdfs/wasitiyyah.pdf', description: 'عقيدة السلف الصالح' },
        { title: 'شرح أصول الإيمان', author: 'ابن باز', pdf: 'assets/pdfs/iman.pdf', description: 'شرح مبسط لأصول الإيمان' }
    ],
    fiqh: [
        { title: 'الخلاصة الفقهية', author: 'ابن باز', pdf: 'assets/pdfs/fiqh.pdf', description: 'ملخص الفقه الإسلامي' },
        { title: 'صفة صلاة النبي', author: 'الألباني', pdf: 'assets/pdfs/prayer.pdf', description: 'كيفية الصلاة الصحيحة' }
    ],
    tafsir: [
        { title: 'تفسير السعدي', author: 'عبد الرحمن السعدي', pdf: 'assets/pdfs/saadi.pdf', description: 'تيسير الكريم الرحمن' },
        { title: 'أسباب النزول', author: 'السيوطي', pdf: 'assets/pdfs/asbab.pdf', description: 'أسباب نزول القرآن' }
    ],
    hadith: [
        { title: 'الأربعون النووية', author: 'النووي', pdf: 'assets/pdfs/nawawi40.pdf', description: '40 حديثاً شريفاً' },
        { title: 'رياض الصالحين', author: 'النووي', pdf: 'assets/pdfs/riyad.pdf', description: 'كتاب الأذكار والآداب' }
    ]
};

// Display Books
function displayBooks(category = 'aqeedah') {
    const booksGrid = document.getElementById('booksGrid');
    if (!booksGrid) return;
    
    const books = booksData[category];
    booksGrid.innerHTML = '';
    
    books.forEach(book => {
        const bookCard = document.createElement('div');
        bookCard.className = 'book-card';
        bookCard.innerHTML = `
            <div class="book-cover">
                <i class="fas fa-book-open"></i>
            </div>
            <div class="book-info">
                <div class="book-title">${book.title}</div>
                <div class="book-author">${book.author}</div>
                <div class="book-description">${book.description}</div>
                <button class="book-read-btn" data-pdf="${book.pdf}">
                    <i class="fas fa-download"></i> تحميل PDF
                </button>
            </div>
        `;
        booksGrid.appendChild(bookCard);
    });
    
    // Add download handlers
    document.querySelectorAll('.book-read-btn').forEach(btn => {
        btn.addEventListener('click', (e) => {
            const pdfUrl = e.target.dataset.pdf || e.target.parentElement.dataset.pdf;
            if (pdfUrl) {
                window.open(pdfUrl, '_blank');
            } else {
                alert('PDF file will be available soon');
            }
        });
    });
}

// Display Sermons
function displaySermons(filterScholar = 'all', filterLanguage = 'all') {
    const sermonsList = document.getElementById('sermonsList');
    if (!sermonsList) return;
    
    let allSermons = [];
    ugandanScholars.forEach(scholar => {
        scholar.lectures.forEach(lecture => {
            allSermons.push({
                scholar: scholar.name,
                scholarId: scholar.id,
                title: lecture.title,
                duration: lecture.duration,
                audio: lecture.audio,
                language: lecture.language
            });
        });
    });
    
    // Apply filters
    if (filterScholar !== 'all') {
        allSermons = allSermons.filter(s => s.scholarId === filterScholar);
    }
    if (filterLanguage !== 'all') {
        allSermons = allSermons.filter(s => s.language === filterLanguage);
    }
    
    sermonsList.innerHTML = '';
    
    allSermons.forEach(sermon => {
        const languageName = {
            'ar': 'العربية',
            'en': 'English',
            'lg': 'Luganda',
            'sw': 'Kiswahili'
        }[sermon.language] || sermon.language;
        
        const sermonItem = document.createElement('div');
        sermonItem.className = 'sermon-item';
        sermonItem.innerHTML = `
            <div class="sermon-info">
                <h4>${sermon.title}</h4>
                <p>${sermon.scholar}</p>
                <div class="sermon-meta">
                    <span><i class="far fa-clock"></i> ${sermon.duration}</span>
                    <span><i class="fas fa-language"></i> ${languageName}</span>
                </div>
            </div>
            <button class="play-sermon" data-audio="${sermon.audio}">
                <i class="fas fa-play"></i>
            </button>
        `;
        sermonsList.appendChild(sermonItem);
    });
    
    // Add audio players
    document.querySelectorAll('.play-sermon').forEach(btn => {
        btn.addEventListener('click', (e) => {
            const audioUrl = btn.dataset.audio;
            if (audioUrl) {
                const audio = new Audio(audioUrl);
                audio.play();
                
                // Change icon while playing
                const icon = btn.querySelector('i');
                icon.className = 'fas fa-pause';
                
                audio.onended = () => {
                    icon.className = 'fas fa-play';
                };
            } else {
                alert('Audio file will be available soon');
            }
        });
    });
}

// Event Listeners for Library and Sermons
document.addEventListener('DOMContentLoaded', () => {
    // Category tabs
    document.querySelectorAll('.category-btn').forEach(btn => {
        btn.addEventListener('click', (e) => {
            document.querySelectorAll('.category-btn').forEach(b => b.classList.remove('active'));
            btn.classList.add('active');
            const category = btn.dataset.category;
            displayBooks(category);
        });
    });
    
    // Initial load
    displayBooks();
    
    // Sermons filters
    const scholarFilter = document.getElementById('scholarFilter');
    const languageFilter = document.getElementById('languageFilter');
    
    if (scholarFilter && languageFilter) {
        displaySermons();
        
        scholarFilter.addEventListener('change', () => {
            displaySermons(scholarFilter.value, languageFilter.value);
        });
        
        languageFilter.addEventListener('change', () => {
            displaySermons(scholarFilter.value, languageFilter.value);
        });
    }
});
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>علماء أوغندا السلفيين - أهل السنة والجماعة</title>
    <link rel="stylesheet" href="../css/style.css">
    <link rel="stylesheet" href="../css/responsive.css">
    <link href="https://fonts.googleapis.com/css2?family=Noto+Naskh+Arabic:wght@400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        .scholars-hero {
            background: linear-gradient(135deg, var(--primary-color), var(--primary-dark));
            margin-top: 70px;
            padding: 60px 0;
            text-align: center;
            color: white;
        }
        
        .scholars-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(350px, 1fr));
            gap: 30px;
            padding: 50px 0;
        }
        
        .scholar-profile-card {
            background: white;
            border-radius: 20px;
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: var(--transition);
        }
        
        body.dark-mode .scholar-profile-card {
            background: var(--card-bg-dark);
        }
        
        .scholar-profile-card:hover {
            transform: translateY(-5px);
            box-shadow: var(--shadow-hover);
        }
        
        .scholar-image {
            width: 100%;
            height: 250px;
            background: var(--primary-color);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 80px;
            color: white;
        }
        
        .scholar-details {
            padding: 20px;
        }
        
        .scholar-name {
            font-size: 1.5rem;
            font-weight: bold;
            margin-bottom: 5px;
            color: var(--primary-color);
        }
        
        .scholar-bio {
            color: var(--text-gray);
            margin: 15px 0;
            line-height: 1.6;
        }
        
        .scholar-specialties {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin: 15px 0;
        }
        
        .specialty-tag {
            background: rgba(10, 77, 60, 0.1);
            color: var(--primary-color);
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 0.85rem;
        }
        
        .lectures-list {
            margin-top: 20px;
        }
        
        .lecture-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 10px;
            border-bottom: 1px solid rgba(0,0,0,0.1);
        }
        
        .lecture-info {
            flex: 1;
        }
        
        .lecture-title {
            font-size: 0.95rem;
            margin-bottom: 5px;
        }
        
        .lecture-meta {
            font-size: 0.8rem;
            color: var(--text-gray);
        }
        
        .play-lecture {
            background: var(--primary-color);
            color: white;
            border: none;
            width: 35px;
            height: 35px;
            border-radius: 50%;
            cursor: pointer;
            transition: var(--transition);
        }
        
        .play-lecture:hover {
            transform: scale(1.1);
        }
        
        .scholar-contact {
            margin-top: 20px;
            display: flex;
            gap: 15px;
            justify-content: center;
        }
        
        .contact-link {
            color: var(--primary-color);
            font-size: 20px;
            transition: var(--transition);
        }
        
        .contact-link:hover {
            color: var(--accent-color);
            transform: translateY(-2px);
        }
    </style>
</head>
<body>
    <nav class="navbar">
        <div class="container">
            <div class="nav-brand">
                <img src="../assets/images/logo.png" alt="Logo" class="logo">
                <span class="brand-text">أهل السنة والجماعة - أوغندا</span>
            </div>
            <ul class="nav-menu">
                <li><a href="../index.html#home">الرئيسية</a></li>
                <li><a href="../index.html#prayer">أوقات الصلاة</a></li>
                <li><a href="../index.html#qibla">القبلة</a></li>
                <li><a href="quran.html">القرآن</a></li>
                <li><a href="../index.html#library">المكتبة</a></li>
                <li><a href="../index.html#sermons">الدروس</a></li>
                <li><a href="live.html">بث مباشر</a></li>
                <li><a href="scholars.html" class="active">العلماء</a></li>
            </ul>
        </div>
    </nav>
    
    <div class="scholars-hero">
        <div class="container">
            <h1><i class="fas fa-users"></i> علماء أوغندا السلفيين</h1>
            <p>علماء ربانيون يدعون إلى منهج أهل السنة والجماعة في أوغندا</p>
        </div>
    </div>
    
    <div class="container">
        <div class="scholars-grid" id="scholarsGrid"></div>
    </div>
    
    <footer class="footer">
        <div class="container">
            <div class="footer-content">
                <div class="footer-section">
                    <h3>عن المنصة</h3>
                    <p>منصة إسلامية سلفية لنشر العلم الشرعي على منهج أهل السنة والجماعة</p>
                </div>
                <div class="footer-section">
                    <h3>روابط مهمة</h3>
                    <ul>
                        <li><a href="../index.html#prayer">أوقات الصلاة</a></li>
                        <li><a href="../index.html#qibla">القبلة</a></li>
                        <li><a href="quran.html">القرآن الكريم</a></li>
                        <li><a href="scholars.html">علماء أوغندا</a></li>
                    </ul>
                </div>
            </div>
            <div class="footer-bottom">
                <p>&copy; 2024 أهل السنة والجماعة - أوغندا</p>
            </div>
        </div>
    </footer>
    
    <script src="../js/scholars.js"></script>
    <script>
        // Display scholars on the page
        function displayScholars() {
            const grid = document.getElementById('scholarsGrid');
            if (!grid) return;
            
            grid.innerHTML = '';
            ugandanScholars.forEach(scholar => {
                const card = document.createElement('div');
                card.className = 'scholar-profile-card';
                card.innerHTML = `
                    <div class="scholar-image">
                        <i class="fas fa-user-graduate"></i>
                    </div>
                    <div class="scholar-details">
                        <h3 class="scholar-name">${scholar.name} <span style="font-size: 0.9rem;">${scholar.nameAr}</span></h3>
                        <p class="scholar-bio">${scholar.bio}</p>
                        <div class="scholar-specialties">
                            ${scholar.specialties.map(spec => `<span class="specialty-tag">${spec}</span>`).join('')}
                        </div>
                        <div class="lectures-list">
                            <h4><i class="fas fa-play-circle"></i> محاضراته:</h4>
                            ${scholar.lectures.map(lecture => `
                                <div class="lecture-item">
                                    <div class="lecture-info">
                                        <div class="lecture-title">${lecture.title}</div>
                                        <div class="lecture-meta">
                                            <span>${lecture.duration}</span> | 
                                            <span>${lecture.language === 'ar' ? 'العربية' : lecture.language === 'lg' ? 'Luganda' : 'English'}</span>
                                        </div>
                                    </div>
                                    <button class="play-lecture" data-audio="${lecture.audio}">
                                        <i class="fas fa-play"></i>
                                    </button>
                                </div>
                            `).join('')}
                        </div>
                    </div>
                `;
                grid.appendChild(card);
            });
            
            // Add audio handlers
            document.querySelectorAll('.play-lecture').forEach(btn => {
                btn.addEventListener('click', (e) => {
                    const audioUrl = btn.dataset.audio;
                    if (audioUrl) {
                        const audio = new Audio(audioUrl);
                        audio.play();
                    } else {
                        alert('سيتم إضافة التسجيل قريباً');
                    }
                });
            });
        }
        
        document.addEventListener('DOMContentLoaded', displayScholars);
    </script>
</body>
</html>
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>البث المباشر - الحرم المكي</title>
    <link rel="stylesheet" href="../css/style.css">
    <link rel="stylesheet" href="../css/responsive.css">
    <link href="https://fonts.googleapis.com/css2?family=Noto+Naskh+Arabic:wght@400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        .live-section {
            margin-top: 70px;
            padding: 50px 0;
        }
        
        .video-container {
            position: relative;
            padding-bottom: 56.25%;
            height: 0;
            overflow: hidden;
            border-radius: 20px;
            margin-bottom: 30px;
        }
        
        .video-container iframe {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            border: none;
        }
        
        .live-info {
            text-align: center;
            margin-bottom: 40px;
        }
        
        .live-badge {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            background: #ff0000;
            color: white;
            padding: 5px 15px;
            border-radius: 50px;
            font-weight: bold;
            margin-bottom: 20px;
        }
        
        .prayer-times-live {
            background: linear-gradient(135deg, var(--primary-color), var(--primary-light));
            border-radius: 20px;
            padding: 30px;
            text-align: center;
            color: white;
        }
        
        .current-prayer {
            font-size: 2rem;
            margin: 20px 0;
        }
        
        .stream-options {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-bottom: 30px;
        }
        
        .stream-btn {
            background: var(--primary-color);
            color: white;
            border: none;
            padding: 15px;
            border-radius: 10px;
            cursor: pointer;
            font-size: 1rem;
            transition: var(--transition);
        }
        
        .stream-btn:hover, .stream-btn.active {
            background: var(--accent-color);
            color: var(--primary-dark);
        }
    </style>
</head>
<body>
    <nav class="navbar">
        <div class="container">
            <div class="nav-brand">
                <img src="../assets/images/logo.png" alt="Logo" class="logo">
                <span class="brand-text">أهل السنة والجماعة - أوغندا</span>
            </div>
            <ul class="nav-menu">
                <li><a href="../index.html#home">الرئيسية</a></li>
                <li><a href="../index.html#prayer">أوقات الصلاة</a></li>
                <li><a href="../index.html#qibla">القبلة</a></li>
                <li><a href="quran.html">القرآن</a></li>
                <li><a href="../index.html#library">المكتبة</a></li>
                <li><a href="../index.html#sermons">الدروس</a></li>
                <li><a href="live.html" class="active">بث مباشر</a></li>
                <li><a href="scholars.html">العلماء</a></li>
            </ul>
        </div>
    </nav>
    
    <div class="live-section">
        <div class="container">
            <div class="live-info">
                <div class="live-badge">
                    <span class="pulse"></span>
                    <span>بث مباشر</span>
                </div>
                <h1>المسجد الحرام - مكة المكرمة</h1>
                <p>شاهد البث المباشر للحرم المكي الشريف على مدار الساعة</p>
            </div>
            
            <div class="stream-options">
                <button class="stream-btn active" data-stream="makkah">المسجد الحرام</button>
                <button class="stream-btn" data-stream="madinah">المسجد النبوي</button>
                <button class="stream-btn" data-stream="quran">قناة القرآن الكريم</button>
            </div>
            
            <div class="video-container" id="videoContainer">
                <iframe src="https://www.youtube.com/embed/1jSw7JZUKTg?autoplay=1" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>
            </div>
            
            <div class="prayer-times-live">
                <h3><i class="fas fa-mosque"></i> أوقات الصلاة في مكة المكرمة</h3>
                <div class="current-prayer" id="currentPrayerMakkah">
                    جاري التحميل...
                </div>
                <div id="prayerTimesMakkah" style="display: flex; justify-content: space-around; flex-wrap: wrap; gap: 10px;"></div>
            </div>
        </div>
    </div>
    
    <footer class="footer">
        <div class="container">
            <div class="footer-bottom">
                <p>&copy; 2024 أهل السنة والجماعة - أوغندا</p>
            </div>
        </div>
    </footer>
    
    <script>
        const streams = {
            makkah: 'https://www.youtube.com/embed/1jSw7JZUKTg?autoplay=1',
            madinah: 'https://www.youtube.com/embed/0y5P6VzOgVk?autoplay=1',
            quran: 'https://www.youtube.com/embed/uY6AqN0T9SA?autoplay=1'
        };
        
        // Stream switching
        document.querySelectorAll('.stream-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.stream-btn').forEach(b => b.classList.remove('active'));
                btn.classList.add('active');
                const stream = btn.dataset.stream;
                const iframe = document.querySelector('#videoContainer iframe');
                iframe.src = streams[stream];
            });
        });
        
        // Fetch Makkah prayer times
        async function fetchMakkahPrayerTimes() {
            try {
                const response = await fetch('https://api.aladhan.com/v1/timings/21.4225/39.8262');
                const data = await response.json();
                const timings = data.data.timings;
                
                const prayers = ['Fajr', 'Dhuhr', 'Asr', 'Maghrib', 'Isha'];
                const prayerDiv = document.getElementById('prayerTimesMakkah');
                prayerDiv.innerHTML = prayers.map(prayer => `
                    <div style="text-align: center;">
                        <div>${prayer === 'Fajr' ? 'الفجر' : prayer === 'Dhuhr' ? 'الظهر' : prayer === 'Asr' ? 'العصر' : prayer === 'Maghrib' ? 'المغرب' : 'العشاء'}</div>
                        <strong>${timings[prayer]}</strong>
                    </div>
                `).join('');
                
                // Find current prayer
                const now = new Date();
                const currentTime = `${now.getHours()}:${now.getMinutes()}`;
                let currentPrayer = '';
                for (let prayer of prayers) {
                    if (timings[prayer] > currentTime) {
                        currentPrayer = prayer;
                        break;
                    }
                }
                if (!currentPrayer) currentPrayer = 'Fajr';
                
                const prayerNames = {
                    'Fajr': 'الفجر',
                    'Dhuhr': 'الظهر',
                    'Asr': 'العصر',
                    'Maghrib': 'المغرب',
                    'Isha': 'العشاء'
                };
                
                document.getElementById('currentPrayerMakkah').innerHTML = `
                    الوقت الحالي: وقت صلاة ${prayerNames[currentPrayer]}
                `;
            } catch (error) {
                console.error('Error fetching Makkah prayer times:', error);
            }
        }
        
        fetchMakkahPrayerTimes();
        setInterval(fetchMakkahPrayerTimes, 60000);
    </script>
</body>
</html>

# portofolio
portofolio website<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Nama Anda — Konsultan Bisnis & Strategi</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; }
  :root {
    --primary: #0f172a;
    --accent: #d4a574;
    --accent-2: #b8864f;
    --bg: #fafaf7;
    --text: #1a1a1a;
    --muted: #6b7280;
    --card: #ffffff;
    --border: #e5e5e5;
  }
  body.dark {
    --primary: #0a0a0a;
    --bg: #0f0f0f;
    --text: #f5f5f5;
    --muted: #a0a0a0;
    --card: #1a1a1a;
    --border: #2a2a2a;
  }
  html { scroll-behavior: smooth; }
  body {
    font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.6;
    transition: background 0.3s, color 0.3s;
  }
  .container { max-width: 1200px; margin: 0 auto; padding: 0 24px; }

  /* NAV */
  nav {
    position: fixed; top: 0; left: 0; right: 0;
    background: rgba(250,250,247,0.85);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--border);
    z-index: 100;
    padding: 16px 0;
  }
  body.dark nav { background: rgba(15,15,15,0.85); }
  .nav-wrap { display: flex; justify-content: space-between; align-items: center; }
  .logo { font-weight: 700; font-size: 1.25rem; letter-spacing: -0.5px; }
  .logo span { color: var(--accent); }
  .nav-links { display: flex; gap: 32px; align-items: center; }
  .nav-links a {
    color: var(--text); text-decoration: none;
    font-size: 0.95rem; font-weight: 500;
    transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--accent); }
  .theme-toggle {
    background: none; border: 1px solid var(--border);
    width: 36px; height: 36px; border-radius: 50%;
    cursor: pointer; color: var(--text);
    display: flex; align-items: center; justify-content: center;
  }
  .menu-btn { display: none; background: none; border: none; cursor: pointer; color: var(--text); font-size: 1.5rem; }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: flex; align-items: center;
    padding-top: 80px;
    position: relative;
    overflow: hidden;
  }
  .hero::before {
    content: '';
    position: absolute;
    top: -20%; right: -10%;
    width: 600px; height: 600px;
    background: radial-gradient(circle, var(--accent) 0%, transparent 70%);
    opacity: 0.15;
    border-radius: 50%;
    z-index: 0;
  }
  .hero-content { position: relative; z-index: 1; max-width: 800px; }
  .hero-badge {
    display: inline-block;
    padding: 6px 14px;
    background: var(--card);
    border: 1px solid var(--border);
    border-radius: 100px;
    font-size: 0.85rem;
    color: var(--muted);
    margin-bottom: 24px;
  }
  .hero-badge::before { content: '● '; color: #22c55e; }
  .hero h1 {
    font-size: clamp(2.5rem, 6vw, 4.5rem);
    font-weight: 800;
    line-height: 1.05;
    letter-spacing: -2px;
    margin-bottom: 24px;
  }
  .hero h1 .accent { color: var(--accent); font-style: italic; font-weight: 500; }
  .hero p {
    font-size: 1.2rem;
    color: var(--muted);
    margin-bottom: 40px;
    max-width: 600px;
  }
  .btn-group { display: flex; gap: 16px; flex-wrap: wrap; }
  .btn {
    padding: 14px 28px;
    border-radius: 100px;
    font-weight: 600;
    text-decoration: none;
    font-size: 0.95rem;
    transition: all 0.3s;
    display: inline-flex;
    align-items: center;
    gap: 8px;
    cursor: pointer;
    border: none;
  }
  .btn-primary {
    background: var(--primary);
    color: var(--bg);
  }
  body.dark .btn-primary { background: var(--accent); color: var(--primary); }
  .btn-primary:hover { transform: translateY(-2px); box-shadow: 0 10px 30px rgba(0,0,0,0.15); }
  .btn-secondary {
    background: transparent;
    color: var(--text);
    border: 1px solid var(--border);
  }
  .btn-secondary:hover { border-color: var(--accent); color: var(--accent); }

  /* SECTION */
  section { padding: 100px 0; }
  .section-label {
    color: var(--accent);
    font-size: 0.85rem;
    font-weight: 600;
    letter-spacing: 2px;
    text-transform: uppercase;
    margin-bottom: 16px;
  }
  .section-title {
    font-size: clamp(2rem, 4vw, 3rem);
    font-weight: 700;
    letter-spacing: -1px;
    margin-bottom: 60px;
    max-width: 700px;
  }

  /* ABOUT */
  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 80px;
    align-items: center;
  }
  .about-img {
    aspect-ratio: 4/5;
    background: linear-gradient(135deg, var(--accent) 0%, var(--accent-2) 100%);
    border-radius: 16px;
    position: relative;
    overflow: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 8rem;
    color: rgba(255,255,255,0.3);
    font-weight: 800;
  }
  .about-text h3 {
    font-size: 1.8rem;
    margin-bottom: 20px;
    letter-spacing: -0.5px;
  }
  .about-text p { color: var(--muted); margin-bottom: 16px; }
  .stats {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 24px;
    margin-top: 40px;
    padding-top: 40px;
    border-top: 1px solid var(--border);
  }
  .stat-num {
    font-size: 2.5rem;
    font-weight: 800;
    color: var(--accent);
    letter-spacing: -1px;
  }
  .stat-label { color: var(--muted); font-size: 0.9rem; }

  /* SERVICES */
  .services-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
    gap: 24px;
  }
  .service-card {
    background: var(--card);
    border: 1px solid var(--border);
    padding: 40px 32px;
    border-radius: 16px;
    transition: all 0.3s;
    position: relative;
    overflow: hidden;
  }
  .service-card:hover {
    transform: translateY(-4px);
    border-color: var(--accent);
    box-shadow: 0 20px 40px rgba(0,0,0,0.08);
  }
  .service-icon {
    width: 56px; height: 56px;
    background: var(--bg);
    border: 1px solid var(--border);
    border-radius: 12px;
    display: flex; align-items: center; justify-content: center;
    font-size: 1.5rem;
    margin-bottom: 24px;
  }
  .service-card h3 { font-size: 1.3rem; margin-bottom: 12px; }
  .service-card p { color: var(--muted); font-size: 0.95rem; }

  /* EXPERIENCE */
  .timeline { max-width: 800px; }
  .timeline-item {
    display: grid;
    grid-template-columns: 150px 1fr;
    gap: 40px;
    padding: 32px 0;
    border-bottom: 1px solid var(--border);
  }
  .timeline-year { color: var(--accent); font-weight: 600; }
  .timeline-item h4 { font-size: 1.2rem; margin-bottom: 4px; }
  .timeline-company { color: var(--muted); font-size: 0.9rem; margin-bottom: 12px; }
  .timeline-item p { color: var(--muted); font-size: 0.95rem; }

  /* TESTIMONIALS */
  .testi-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
    gap: 24px;
  }
  .testi-card {
    background: var(--card);
    border: 1px solid var(--border);
    padding: 32px;
    border-radius: 16px;
  }
  .testi-quote {
    font-size: 1.05rem;
    margin-bottom: 24px;
    line-height: 1.7;
  }
  .testi-author { display: flex; align-items: center; gap: 12px; }
  .testi-avatar {
    width: 44px; height: 44px;
    border-radius: 50%;
    background: linear-gradient(135deg, var(--accent), var(--accent-2));
    display: flex; align-items: center; justify-content: center;
    color: white; font-weight: 700;
  }
  .testi-name { font-weight: 600; font-size: 0.95rem; }
  .testi-role { color: var(--muted); font-size: 0.85rem; }

  /* CONTACT */
  .contact-box {
    background: var(--primary);
    color: var(--bg);
    padding: 80px 60px;
    border-radius: 24px;
    text-align: center;
    position: relative;
    overflow: hidden;
  }
  body.dark .contact-box { background: var(--card); color: var(--text); border: 1px solid var(--border); }
  .contact-box::before {
    content: '';
    position: absolute;
    top: -50%; left: -50%;
    width: 200%; height: 200%;
    background: radial-gradient(circle, var(--accent) 0%, transparent 50%);
    opacity: 0.1;
  }
  .contact-box > * { position: relative; z-index: 1; }
  .contact-box h2 {
    font-size: clamp(2rem, 4vw, 3rem);
    margin-bottom: 16px;
    letter-spacing: -1px;
  }
  .contact-box p { opacity: 0.8; margin-bottom: 32px; max-width: 500px; margin-left: auto; margin-right: auto; }
  .contact-box .btn-primary {
    background: var(--accent);
    color: var(--primary);
  }
  .contact-info {
    display: flex;
    justify-content: center;
    gap: 40px;
    margin-top: 40px;
    flex-wrap: wrap;
    font-size: 0.9rem;
    opacity: 0.9;
  }

  /* FOOTER */
  footer {
    padding: 40px 0;
    border-top: 1px solid var(--border);
    text-align: center;
    color: var(--muted);
    font-size: 0.9rem;
  }

  /* RESPONSIVE */
  @media (max-width: 768px) {
    .nav-links { display: none; }
    .menu-btn { display: block; }
    .about-grid { grid-template-columns: 1fr; gap: 40px; }
    .timeline-item { grid-template-columns: 1fr; gap: 8px; }
    .contact-box { padding: 50px 24px; }
    section { padding: 70px 0; }
  }

  /* ANIMATIONS */
  .fade-in {
    opacity: 0;
    transform: translateY(30px);
    transition: all 0.8s ease;
  }
  .fade-in.visible { opacity: 1; transform: translateY(0); }
</style>
</head>
<body>

<nav>
  <div class="container nav-wrap">
    <div class="logo">Nama<span>.</span></div>
    <div class="nav-links">
      <a href="#about">Tentang</a>
      <a href="#services">Layanan</a>
      <a href="#experience">Pengalaman</a>
      <a href="#contact">Kontak</a>
      <button class="theme-toggle" onclick="toggleTheme()">🌙</button>
    </div>
    <button class="menu-btn" onclick="toggleTheme()">🌙</button>
  </div>
</nav>

<!-- HERO -->
<section class="hero">
  <div class="container">
    <div class="hero-content">
      <div class="hero-badge">Tersedia untuk proyek baru</div>
      <h1>Membantu bisnis <span class="accent">tumbuh</span> dengan strategi yang terukur.</h1>
      <p>Saya adalah konsultan bisnis & strategi dengan pengalaman 10+ tahun membantu perusahaan skala menengah hingga enterprise mencapai target pertumbuhan mereka.</p>
      <div class="btn-group">
        <a href="#contact" class="btn btn-primary">Konsultasi Gratis →</a>
        <a href="#services" class="btn btn-secondary">Lihat Layanan</a>
      </div>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="container">
    <div class="about-grid">
      <div class="about-img fade-in">NA</div>
      <div class="about-text fade-in">
        <div class="section-label">Tentang Saya</div>
        <h3>Konsultan yang fokus pada hasil nyata, bukan sekadar presentasi.</h3>
        <p>Saya percaya bahwa konsultan terbaik adalah yang bisa duduk bersama klien, memahami masalah dari akar, dan memberikan solusi yang bisa dieksekusi — bukan slide deck yang menumpuk di meja.</p>
        <p>Dengan latar belakang di industri teknologi, finansial, dan manufaktur, saya membawa perspektif lintas industri yang unik untuk setiap proyek.</p>
        <div class="stats">
          <div>
            <div class="stat-num">10+</div>
            <div class="stat-label">Tahun Pengalaman</div>
          </div>
          <div>
            <div class="stat-num">80+</div>
            <div class="stat-label">Klien Puas</div>
          </div>
          <div>
            <div class="stat-num">150+</div>
            <div class="stat-label">Proyek Selesai</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- SERVICES -->
<section id="services">
  <div class="container">
    <div class="section-label">Layanan</div>
    <h2 class="section-title">Apa yang bisa saya bantu untuk bisnis Anda.</h2>
    <div class="services-grid">
      <div class="service-card fade-in">
        <div class="service-icon">📊</div>
        <h3>Strategi Bisnis</h3>
        <p>Menyusun roadmap pertumbuhan, business model canvas, dan strategic planning yang actionable untuk 1-5 tahun ke depan.</p>
      </div>
      <div class="service-card fade-in">
        <div class="service-icon">⚙️</div>
        <h3>Operasional & Efisiensi</h3>
        <p>Optimasi proses bisnis, cost reduction, dan implementasi sistem operasional yang scalable dan efisien.</p>
      </div>
      <div class="service-card fade-in">
        <div class="service-icon">🚀</div>
        <h3>Growth & Scaling</h3>
        <p>Membantu startup dan SME scale-up dari fase validasi ke pertumbuhan eksponensial dengan framework yang proven.</p>
      </div>
      <div class="service-card fade-in">
        <div class="service-icon">💼</div>
        <h3>Executive Advisory</h3>
        <p>Sounding board untuk C-level dalam pengambilan keputusan strategis, M&A, dan transformasi organisasi.</p>
      </div>
      <div class="service-card fade-in">
        <div class="service-icon">📈</div>
        <h3>Market Entry</h3>
        <p>Analisis pasar, competitive landscape, dan go-to-market strategy untuk ekspansi ke segmen atau wilayah baru.</p>
      </div>
      <div class="service-card fade-in">
        <div class="service-icon">🎯</div>
        <h3>Turnaround Strategy</h3>
        <p>Diagnosa masalah bisnis, restrukturisasi, dan recovery plan untuk perusahaan yang mengalami penurunan performa.</p>
      </div>
    </div>
  </div>
</section>

<!-- EXPERIENCE -->
<section id="experience">
  <div class="container">
    <div class="section-label">Pengalaman</div>
    <h2 class="section-title">Perjalanan profesional saya.</h2>
    <div class="timeline">
      <div class="timeline-item fade-in">
        <div class="timeline-year">2020 — Sekarang</div>
        <div>
          <h4>Independent Strategy Consultant</h4>
          <div class="timeline-company">Self-employed</div>
          <p>Membantu 30+ klien dari berbagai industri dalam penyusunan strategi, operasional, dan growth planning.</p>
        </div>
      </div>
      <div class="timeline-item fade-in">
        <div class="timeline-year">2016 — 2020</div>
        <div>
          <h4>Senior Consultant</h4>
          <div class="timeline-company">Big 4 Consulting Firm</div>
          <p>Memimpin tim konsultan dalam proyek transformasi bisnis untuk klien korporasi dan BUMN.</p>
        </div>
      </div>
      <div class="timeline-item fade-in">
        <div class="timeline-year">2013 — 2016</div>
        <div>
          <h4>Business Analyst</h4>
          <div class="timeline-company">Multinational Corporation</div>
          <p>Analisis bisnis dan strategi untuk unit bisnis regional Asia Tenggara.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- TESTIMONIALS -->
<section>
  <div class="container">
    <div class="section-label">Testimoni</div>
    <h2 class="section-title">Apa kata klien tentang kerja sama dengan saya.</h2>
    <div class="testi-grid">
      <div class="testi-card fade-in">
        <div class="testi-quote">"Pendekatannya sangat praktis dan grounded. Bukan cuma teori, tapi benar-benar bisa dieksekusi tim kami. Revenue naik 40% dalam 8 bulan."</div>
        <div class="testi-author">
          <div class="testi-avatar">AS</div>
          <div>
            <div class="testi-name">Andi Saputra</div>
            <div class="testi-role">CEO, Tech Startup</div>
          </div>
        </div>
      </div>
      <div class="testi-card fade-in">
        <div class="testi-quote">"Salah satu konsultan terbaik yang pernah kami ajak kerja sama. Pemahamannya terhadap industri sangat dalam dan rekomendasinya selalu on-point."</div>
        <div class="testi-author">
          <div class="testi-avatar">RW</div>
          <div>
            <div class="testi-name">Rina Wijaya</div>
            <div class="testi-role">COO, Manufacturing Co.</div>
          </div>
        </div>
      </div>
      <div class="testi-card fade-in">
        <div class="testi-quote">"Proses konsultasinya terstruktur, transparan, dan hasilnya measurable. Sangat direkomendasikan untuk founder yang butuh strategic partner."</div>
        <div class="testi-author">
          <div class="testi-avatar">BH</div>
          <div>
            <div class="testi-name">Budi Hartono</div>
            <div class="testi-role">Founder, Fintech</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="container">
    <div class="contact-box fade-in">
      <h2>Mari diskusikan proyek Anda.</h2>
      <p>Jadwalkan sesi konsultasi gratis 30 menit untuk membahas tantangan bisnis Anda dan bagaimana saya bisa membantu.</p>
      <a href="mailto:email@anda.com" class="btn btn-primary">Jadwalkan Panggilan →</a>
      <div class="contact-info">
        <div>📧 email@anda.com</div>
        <div>📱 +62 812 3456 7890</div>
        <div>📍 Jakarta, Indonesia</div>
      </div>
    </div>
  </div>
</section>

<footer>
  <div class="container">
    © 2026 Nama Anda. Dibuat dengan ❤️ di Indonesia.
  </div>
</footer>

<script>
  // Theme toggle
  function toggleTheme() {
    document.body.classList.toggle('dark');
    const isDark = document.body.classList.contains('dark');
    localStorage.setItem('theme', isDark ? 'dark' : 'light');
    document.querySelectorAll('.theme-toggle, .menu-btn').forEach(b => b.textContent = isDark ? '☀️' : '🌙');
  }
  if (localStorage.getItem('theme') === 'dark') toggleTheme();

  // Scroll animation
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible'); });
  }, { threshold: 0.1 });
  document.querySelectorAll('.fade-in').forEach(el => observer.observe(el));
</script>

</body>
</html>

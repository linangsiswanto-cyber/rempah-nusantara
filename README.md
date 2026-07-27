<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>RempahTani — Portal Petani Rempah Indonesia</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=Fraunces:opsz,wght@9..144,500;9..144,700;9..144,900&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #eef3ea;
  --bg-alt: #e4ede0;
  --text: #183126;
  --muted: #5b6f63;
  --primary: #2f6b4f;
  --primary-dark: #204e3a;
  --primary-soft: #dbeadf;
  --success: #2f8f5b;
  --danger: #c95a4a;
  --stable: #5b6f63;
  --border: rgba(24, 49, 38, 0.10);
  --shadow: 0 20px 45px rgba(24, 49, 38, 0.08);
  --radius: 20px;
  --container: 1160px;
}

* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  font-family: "Inter", sans-serif;
  color: var(--text);
  background:
    radial-gradient(circle at top, rgba(47, 107, 79, 0.10), transparent 35%),
    linear-gradient(180deg, #f8fbf7 0%, var(--bg) 100%);
}

a {
  color: inherit;
  text-decoration: none;
}

img {
  max-width: 100%;
  display: block;
}

.container {
  width: min(100% - 32px, var(--container));
  margin-inline: auto;
}

.section {
  padding: 88px 0;
}

.section-alt {
  background: linear-gradient(180deg, var(--bg-alt), #f7faf6);
}

.section-head {
  margin-bottom: 28px;
}

.section-head h2 {
  margin: 0 0 10px;
  font-family: "Fraunces", serif;
  font-size: clamp(1.6rem, 3vw, 2.4rem);
  line-height: 1.1;
}

.section-head p {
  margin: 0;
  color: var(--muted);
  max-width: 680px;
}

/* Header */
.header {
  position: sticky;
  top: 0;
  z-index: 50;
  backdrop-filter: blur(16px);
  background: rgba(248, 251, 247, 0.78);
  border-bottom: 1px solid rgba(24, 49, 38, 0.08);
}

.nav-wrap {
  min-height: 76px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 18px;
}

.logo {
  display: inline-flex;
  align-items: center;
  gap: 10px;
  font-weight: 800;
  letter-spacing: -0.02em;
}

.logo-mark {
  display: grid;
  place-items: center;
  width: 40px;
  height: 40px;
  border-radius: 14px;
  background: var(--primary-soft);
  box-shadow: inset 0 0 0 1px rgba(47, 107, 79, 0.08);
}

.nav {
  display: flex;
  gap: 24px;
  color: var(--muted);
}

.nav a {
  position: relative;
  padding: 8px 0;
  transition: color 0.2s ease;
}

.nav a:hover {
  color: var(--primary);
}

.nav a::after {
  content: "";
  position: absolute;
  left: 0;
  bottom: 0;
  width: 100%;
  height: 2px;
  background: var(--primary);
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.2s ease;
}

.nav a:hover::after {
  transform: scaleX(1);
}

/* Buttons */
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  border: 0;
  border-radius: 999px;
  padding: 13px 18px;
  font-weight: 600;
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;
}

.btn:hover {
  transform: translateY(-1px);
}

.btn-primary {
  color: #fff;
  background: linear-gradient(135deg, var(--primary), #3d805e);
  box-shadow: 0 10px 24px rgba(47, 107, 79, 0.22);
}

.btn-primary:hover {
  background: linear-gradient(135deg, var(--primary-dark), var(--primary));
}

.btn-secondary {
  color: var(--primary);
  background: #fff;
  border: 1px solid rgba(47, 107, 79, 0.14);
}

.badge {
  display: inline-flex;
  align-items: center;
  width: fit-content;
  padding: 8px 12px;
  border-radius: 999px;
  background: rgba(47, 107, 79, 0.10);
  color: var(--primary);
  font-weight: 600;
  margin-bottom: 18px;
}

/* Hero */
.hero {
  padding: 76px 0 34px;
}

.hero-grid {
  display: grid;
  grid-template-columns: 1.1fr 0.9fr;
  gap: 34px;
  align-items: center;
}

.hero-content h1 {
  margin: 0 0 16px;
  font-family: "Fraunces", serif;
  font-weight: 700;
  font-size: clamp(2.3rem, 5vw, 4.5rem);
  line-height: 1.02;
  letter-spacing: -0.03em;
  max-width: 14ch;
}

.hero-content p {
  margin: 0 0 28px;
  color: var(--muted);
  font-size: 1.05rem;
  line-height: 1.7;
  max-width: 58ch;
}

.hero-actions {
  display: flex;
  gap: 14px;
  flex-wrap: wrap;
  margin-bottom: 28px;
}

.hero-stats {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 14px;
}

.stat-card {
  background: rgba(255, 255, 255, 0.78);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: 18px;
  box-shadow: var(--shadow);
}

.stat-card strong {
  display: block;
  font-size: 1.5rem;
  margin-bottom: 4px;
  color: var(--primary-dark);
}

.stat-card span {
  color: var(--muted);
  font-size: 0.95rem;
}

.hero-visual {
  position: relative;
}

.hero-image {
  width: 100%;
  height: 560px;
  object-fit: cover;
  border-radius: 30px;
  box-shadow: var(--shadow);
  border: 1px solid rgba(255, 255, 255, 0.7);
}

/* Cards */
.feature-grid,
.price-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
  gap: 18px;
}

.feature-card,
.price-card,
.weather-card,
.calc-card,
.assistant-preview {
  background: rgba(255, 255, 255, 0.9);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  box-shadow: var(--shadow);
}

.feature-card {
  padding: 24px;
  transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.feature-card:hover,
.price-card:hover {
  transform: translateY(-4px);
}

.feature-icon {
  width: 54px;
  height: 54px;
  display: grid;
  place-items: center;
  border-radius: 18px;
  background: var(--primary-soft);
  font-size: 1.35rem;
  margin-bottom: 16px;
}

.feature-card h3,
.price-card h3 {
  margin: 0 0 8px;
  font-size: 1.1rem;
}

.feature-card p {
  margin: 0;
  color: var(--muted);
  line-height: 1.7;
}

/* Harga */
.price-toolbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 12px;
  margin-bottom: 18px;
}

.updated-label {
  color: var(--muted);
  font-size: 0.92rem;
}

.price-card {
  padding: 22px;
  border-left: 4px solid var(--primary);
}

.price-value {
  font-size: 1.6rem;
  font-weight: 800;
  margin: 10px 0 14px;
}

.trend {
  display: inline-flex;
  align-items: center;
  padding: 7px 10px;
  border-radius: 999px;
  font-size: 0.9rem;
  font-weight: 600;
}

.trend-up {
  background: rgba(47, 143, 91, 0.12);
  color: var(--success);
}

.trend-down {
  background: rgba(201, 90, 74, 0.12);
  color: var(--danger);
}

.trend-stable {
  background: rgba(91, 111, 99, 0.12);
  color: var(--stable);
}

/* Weather */
.weather-card {
  padding: 24px;
}

.weather-search {
  display: grid;
  grid-template-columns: 1fr auto auto;
  gap: 12px;
  margin-bottom: 20px;
}

.weather-search input,
.calc-form input,
.calc-form select,
.chat-footer input {
  width: 100%;
  border: 1px solid rgba(24, 49, 38, 0.12);
  border-radius: 14px;
  padding: 14px 15px;
  font: inherit;
  background: #fff;
  outline: none;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.weather-search input:focus,
.calc-form input:focus,
.calc-form select:focus,
.chat-footer input:focus {
  border-color: rgba(47, 107, 79, 0.45);
  box-shadow: 0 0 0 4px rgba(47, 107, 79, 0.10);
}

.weather-result {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 18px;
  align-items: center;
  padding: 24px;
  border-radius: 24px;
  background: linear-gradient(135deg, rgba(47, 107, 79, 0.10), rgba(236, 243, 234, 0.75));
}

.weather-main h3 {
  margin: 0 0 8px;
  font-size: 1.4rem;
}

.weather-temp {
  margin: 0;
  font-size: 3rem;
  font-weight: 800;
  letter-spacing: -0.05em;
  color: var(--primary-dark);
}

.weather-desc {
  margin: 4px 0 0;
  color: var(--muted);
}

.weather-details {
  display: grid;
  gap: 10px;
  min-width: 220px;
}

.weather-details div {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 12px 14px;
  border-radius: 14px;
  background: rgba(255, 255, 255, 0.7);
}

/* Kalkulator */
.calc-card {
  display: grid;
  grid-template-columns: 0.9fr 1.1fr;
  gap: 20px;
  padding: 24px;
}

.calc-form label {
  display: block;
  margin-bottom: 8px;
  font-weight: 600;
}

.calc-form select {
  margin-bottom: 4px;
}

.input-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 14px;
  margin: 16px 0;
}

.calc-result {
  padding: 24px;
  border-radius: 24px;
  background: linear-gradient(180deg, #f7fbf6, #eef5ea);
}

.calc-result h3 {
  margin: 0 0 10px;
}

.calc-result p {
  margin: 0 0 18px;
  color: var(--muted);
}

.result-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 14px;
}

.result-box {
  background: #fff;
  border: 1px solid var(--border);
  border-radius: 18px;
  padding: 18px;
}

.result-box span {
  display: block;
  color: var(--muted);
  margin-bottom: 6px;
  font-size: 0.95rem;
}

.result-box strong {
  font-size: 1.4rem;
  color: var(--primary-dark);
}

/* Assistant */
.assistant-preview {
  padding: 24px;
}

.chat-window {
  display: grid;
  gap: 12px;
  max-width: 760px;
}

.chat-message {
  width: fit-content;
  max-width: 80%;
  padding: 12px 14px;
  border-radius: 18px;
  line-height: 1.6;
}

.chat-message.bot {
  background: #edf5ef;
  color: var(--text);
  border-bottom-left-radius: 6px;
}

.chat-message.user {
  margin-left: auto;
  background: var(--primary);
  color: #fff;
  border-bottom-right-radius: 6px;
}

.assistant-note {
  margin: 18px 0 0;
  color: var(--muted);
}

/* Floating Chat */
.chat-float {
  position: fixed;
  right: 22px;
  bottom: 22px;
  width: 58px;
  height: 58px;
  border: 0;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--primary), #3f8c66);
  color: #fff;
  font-size: 1.3rem;
  box-shadow: 0 18px 40px rgba(47, 107, 79, 0.26);
  cursor: pointer;
  z-index: 80;
}

.chat-widget {
  position: fixed;
  right: 22px;
  bottom: 92px;
  width: min(360px, calc(100vw - 32px));
  background: #fff;
  border: 1px solid var(--border);
  border-radius: 24px;
  box-shadow: var(--shadow);
  overflow: hidden;
  display: none;
  z-index: 90;
}

.chat-widget.active {
  display: block;
}

.chat-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 18px;
  background: linear-gradient(135deg, var(--primary), #3d805e);
  color: #fff;
}

.chat-header button {
  border: 0;
  background: transparent;
  color: #fff;
  font-size: 1.6rem;
  cursor: pointer;
  line-height: 1;
}

.chat-body {
  padding: 16px;
  display: grid;
  gap: 10px;
  max-height: 320px;
  overflow: auto;
  background: #fbfdf9;
}

.chat-footer {
  display: grid;
  grid-template-columns: 1fr auto;
  gap: 10px;
  padding: 14px;
  border-top: 1px solid var(--border);
  background: #fff;
}

.chat-footer button {
  border: 0;
  border-radius: 14px;
  background: var(--primary);
  color: #fff;
  padding: 0 16px;
  font-weight: 600;
  cursor: pointer;
}

/* Responsive */
@media (max-width: 1024px) {
  .hero-grid,
  .calc-card,
  .weather-result {
    grid-template-columns: 1fr;
  }

  .hero-image {
    height: 420px;
  }
}

@media (max-width: 768px) {
  .nav {
    display: none;
  }

  .section {
    padding: 68px 0;
  }

  .hero {
    padding-top: 54px;
  }

  .hero-stats,
  .input-row,
  .result-grid,
  .weather-search {
    grid-template-columns: 1fr;
  }

  .weather-details {
    min-width: 0;
  }

  .price-toolbar {
    flex-direction: column;
    align-items: flex-start;
    gap: 8px;
  }
}

</style>
</head>
<body>

<header class="header">
  <div class="container nav-wrap">
    <a href="#beranda" class="logo">
      <span class="logo-mark">🌿</span>
      RempahTani
    </a>
    <nav class="nav">
      <a href="#harga">Harga Komoditas</a>
      <a href="#cuaca">Cuaca</a>
      <a href="#kalkulator">Kalkulator Tanam</a>
      <a href="#asisten">Asisten Tani</a>
    </nav>
    <a href="#kalkulator" class="btn btn-primary">Mulai Hitung Lahan</a>
  </div>
</header>

<main>

  <!-- HERO -->
  <section id="beranda" class="hero">
    <div class="container hero-grid">
      <div class="hero-content">
        <span class="badge">🌱 Untuk Petani Rempah Nusantara</span>
        <h1>Rempah Indonesia, Dikelola dengan Data</h1>
        <p>RempahTani membantu petani lada, pala, cengkeh, kapulaga, kayu manis, vanili, dan kunyit memantau harga pasar, cuaca lahan, dan merencanakan pola tanam — semua dalam satu portal yang mudah dipakai.</p>
        <div class="hero-actions">
          <a href="#harga" class="btn btn-primary">Lihat Harga Hari Ini</a>
          <a href="#kalkulator" class="btn btn-secondary">Hitung Kebutuhan Bibit</a>
        </div>
        <div class="hero-stats">
          <div class="stat-card">
            <strong>8</strong>
            <span>Komoditas rempah dipantau</span>
          </div>
          <div class="stat-card">
            <strong>34</strong>
            <span>Provinsi tercakup</span>
          </div>
          <div class="stat-card">
            <strong>24/7</strong>
            <span>Asisten tani daring</span>
          </div>
        </div>
      </div>
      <div class="hero-visual">
        <img class="hero-image" src="https://images.unsplash.com/photo-1596040033229-a9821ebd058d?q=80&w=1200&auto=format&fit=crop" alt="Perkebunan rempah Indonesia">
      </div>
    </div>
  </section>

  <!-- FITUR -->
  <section class="section">
    <div class="container">
      <div class="section-head">
        <h2>Semua yang Dibutuhkan Petani Rempah</h2>
        <p>Dari pantauan harga hingga rencana tanam, RempahTani merangkum informasi penting jadi satu portal sederhana.</p>
      </div>
      <div class="feature-grid">
        <div class="feature-card">
          <div class="feature-icon">📈</div>
          <h3>Harga Komoditas Real-time</h3>
          <p>Pantau tren harga 8 rempah utama lengkap dengan indikator naik, turun, atau stabil setiap hari.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">⛅</div>
          <h3>Cuaca Lahan Akurat</h3>
          <p>Cek cuaca terkini di kota atau kabupaten Anda untuk menentukan waktu tanam dan panen terbaik.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">📐</div>
          <h3>Kalkulator Jarak Tanam</h3>
          <p>Masukkan luas lahan, dapatkan jumlah tanaman, kebutuhan bibit, dan tiang panjat secara instan.</p>
        </div>
        <div class="feature-card">
          <div class="feature-icon">💬</div>
          <h3>Asisten Tani Pintar</h3>
          <p>Tanyakan apa saja seputar budidaya rempah, hama, pupuk, hingga strategi jual hasil panen.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- HARGA KOMODITAS -->
  <section id="harga" class="section section-alt">
    <div class="container">
      <div class="price-toolbar">
        <div class="section-head" style="margin-bottom:0;">
          <h2>Harga Komoditas Rempah</h2>
          <p>Referensi harga pasar rata-rata tingkat petani.</p>
        </div>
        <span class="updated-label" id="updatedLabel">Terakhir diperbarui: —</span>
      </div>
      <div class="price-grid" id="priceGrid"></div>
    </div>
  </section>

  <!-- CUACA -->
  <section id="cuaca" class="section">
    <div class="container">
      <div class="section-head">
        <h2>Cuaca untuk Lahan Anda</h2>
        <p>Data cuaca langsung dari Open-Meteo. Cari nama kota atau gunakan lokasi saat ini.</p>
      </div>
      <div class="weather-card">
        <div class="weather-search">
          <input type="text" id="citySearch" placeholder="Cari kota, contoh: Bandung">
          <button class="btn btn-primary" id="searchWeatherBtn">Cari</button>
          <button class="btn btn-secondary" id="locateBtn">📍 Lokasi Saya</button>
        </div>
        <div id="weatherResult">
          <div class="weather-result">
            <div class="weather-main">
              <h3 id="weatherCity">Memuat cuaca Semarang…</h3>
              <p class="weather-temp" id="weatherTemp">—°</p>
              <p class="weather-desc" id="weatherDesc">Mengambil data cuaca terkini…</p>
            </div>
            <div class="weather-details" id="weatherDetails"></div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- KALKULATOR -->
  <section id="kalkulator" class="section section-alt">
    <div class="container">
      <div class="section-head">
        <h2>Kalkulator Jarak Tanam</h2>
        <p>Rencanakan kebutuhan bibit dan tiang panjat sesuai luas lahan dan jenis komoditas.</p>
      </div>
      <div class="calc-card">
        <form class="calc-form" id="calcForm">
          <label for="calcCommodity">Pilih Komoditas</label>
          <select id="calcCommodity"></select>

          <div class="input-row">
            <div>
              <label for="landLength">Panjang Lahan (m)</label>
              <input type="number" id="landLength" value="50" min="1" step="0.1">
            </div>
            <div>
              <label for="landWidth">Lebar Lahan (m)</label>
              <input type="number" id="landWidth" value="20" min="1" step="0.1">
            </div>
          </div>

          <div class="input-row">
            <div>
              <label for="reserveRate">Cadangan Bibit (%)</label>
              <input type="number" id="reserveRate" value="10" min="0" max="100" step="1">
            </div>
          </div>

          <button type="submit" class="btn btn-primary" style="width:100%;">Hitung Sekarang</button>
        </form>

        <div class="calc-result">
          <h3>Hasil Perhitungan</h3>
          <p id="calcSpacingNote">Jarak tanam mengikuti standar komoditas terpilih.</p>
          <div class="result-grid">
            <div class="result-box">
              <span>Jumlah Tanaman</span>
              <strong id="resultPlants">—</strong>
            </div>
            <div class="result-box">
              <span>Kebutuhan Bibit + Cadangan</span>
              <strong id="resultSeeds">—</strong>
            </div>
            <div class="result-box">
              <span>Tiang Panjat Dibutuhkan</span>
              <strong id="resultPoles">—</strong>
            </div>
            <div class="result-box">
              <span>Luas Lahan</span>
              <strong id="resultArea">—</strong>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ASISTEN PREVIEW -->
  <section id="asisten" class="section">
    <div class="container">
      <div class="section-head">
        <h2>Asisten Tani Pintar</h2>
        <p>Punya pertanyaan seputar budidaya rempah? Tanyakan langsung, kapan saja.</p>
      </div>
      <div class="assistant-preview">
        <div class="chat-window">
          <div class="chat-message bot">Halo! Saya Asisten Tani RempahTani. Ada yang bisa saya bantu soal rempah hari ini?</div>
          <div class="chat-message user">Kapan waktu terbaik menanam kapulaga?</div>
          <div class="chat-message bot">Kapulaga sebaiknya ditanam di awal musim hujan, pada lahan dengan naungan 40–60% dan ketinggian 600–1200 mdpl.</div>
        </div>
        <p class="assistant-note">Klik ikon chat 💬 di pojok kanan bawah untuk mulai bertanya ke Asisten Tani.</p>
      </div>
    </div>
  </section>

</main>

<footer class="section-alt" style="padding:36px 0;">
  <div class="container" style="display:flex; justify-content:space-between; flex-wrap:wrap; gap:12px; color:var(--muted);">
    <span>© 2026 RempahTani — Portal Petani Rempah Indonesia</span>
    <span>Dibuat untuk petani, oleh petani.</span>
  </div>
</footer>

<!-- FLOATING CHAT -->
<button class="chat-float" id="chatToggle" aria-label="Buka Asisten Tani">💬</button>
<div class="chat-widget" id="chatWidget">
  <div class="chat-header">
    <span>🌿 Asisten Tani</span>
    <button id="chatClose" aria-label="Tutup">×</button>
  </div>
  <div class="chat-body" id="chatBody">
    <div class="chat-message bot">Halo! Tanyakan apa saja tentang budidaya rempah, harga, atau tips pertanian.</div>
  </div>
  <div class="chat-footer">
    <input type="text" id="chatInput" placeholder="Tulis pertanyaan Anda...">
    <button id="chatSend">Kirim</button>
  </div>
</div>

<script>
/* ============================================================
   HARGA_DATA
   Untuk update harga: ubah "tanggal" dan angka "harga" di bawah.
   Tidak perlu mengubah struktur/urutan properti lainnya.
   trend: "up" | "down" | "stable"
   ============================================================ */
const HARGA_DATA = {
  tanggal: "28 Juli 2026",
  komoditas: [
    { nama: "Lada Hitam",  satuan: "kg", harga: 78000,  trend: "up",     persen: 2.4 },
    { nama: "Lada Putih",  satuan: "kg", harga: 112000, trend: "up",     persen: 1.8 },
    { nama: "Kapulaga",    satuan: "kg", harga: 165000, trend: "stable", persen: 0.0 },
    { nama: "Pala",        satuan: "kg", harga: 95000,  trend: "down",   persen: 1.2 },
    { nama: "Cengkeh",     satuan: "kg", harga: 118000, trend: "up",     persen: 3.1 },
    { nama: "Kayu Manis",  satuan: "kg", harga: 42000,  trend: "stable", persen: 0.0 },
    { nama: "Vanili",      satuan: "kg", harga: 385000, trend: "down",   persen: 4.6 },
    { nama: "Kunyit",      satuan: "kg", harga: 18000,  trend: "up",     persen: 1.0 }
  ]
};

/* ============================================================
   DATA JARAK TANAM PER KOMODITAS
   jarak dalam meter, butuhTiang: apakah perlu tiang panjat
   ============================================================ */
const JARAK_TANAM = {
  "Lada Hitam":  { jarak: 2.5, butuhTiang: true },
  "Lada Putih":  { jarak: 2.5, butuhTiang: true },
  "Kapulaga":    { jarak: 2.0, butuhTiang: false },
  "Pala":        { jarak: 9.0, butuhTiang: false },
  "Cengkeh":     { jarak: 8.0, butuhTiang: false },
  "Kayu Manis":  { jarak: 3.0, butuhTiang: false },
  "Vanili":      { jarak: 2.5, butuhTiang: true },
  "Kunyit":      { jarak: 0.4, butuhTiang: false }
};

const TREND_LABEL = { up: "Naik", down: "Turun", stable: "Stabil" };
const TREND_ICON = { up: "▲", down: "▼", stable: "▬" };

/* ---------------- HARGA KOMODITAS ---------------- */
function renderHarga() {
  const grid = document.getElementById("priceGrid");
  const updatedLabel = document.getElementById("updatedLabel");
  updatedLabel.textContent = `Terakhir diperbarui: ${HARGA_DATA.tanggal}`;

  grid.innerHTML = HARGA_DATA.komoditas.map(item => `
    <div class="price-card">
      <h3>${item.nama}</h3>
      <div class="price-value">Rp${item.harga.toLocaleString("id-ID")}<span style="font-size:0.95rem; color:var(--muted); font-weight:500;"> /${item.satuan}</span></div>
      <span class="trend trend-${item.trend}">${TREND_ICON[item.trend]} ${TREND_LABEL[item.trend]}${item.persen ? " " + item.persen + "%" : ""}</span>
    </div>
  `).join("");
}

/* ---------------- CUACA (Open-Meteo) ---------------- */
async function geocodeCity(name) {
  const url = `https://geocoding-api.open-meteo.com/v1/search?name=${encodeURIComponent(name)}&count=1&language=id&format=json`;
  const res = await fetch(url);
  const data = await res.json();
  if (!data.results || data.results.length === 0) return null;
  const r = data.results[0];
  return { name: r.name, admin: r.admin1 || "", lat: r.latitude, lon: r.longitude };
}

const WEATHER_CODE_MAP = {
  0: "Cerah", 1: "Cerah Berawan", 2: "Berawan Sebagian", 3: "Berawan",
  45: "Berkabut", 48: "Kabut Beku",
  51: "Gerimis Ringan", 53: "Gerimis", 55: "Gerimis Lebat",
  61: "Hujan Ringan", 63: "Hujan Sedang", 65: "Hujan Lebat",
  71: "Salju Ringan", 73: "Salju Sedang", 75: "Salju Lebat",
  80: "Hujan Lokal Ringan", 81: "Hujan Lokal Sedang", 82: "Hujan Lokal Lebat",
  95: "Badai Petir", 96: "Badai Petir + Hujan Es"
};

async function fetchWeather(lat, lon, label) {
  try {
    const url = `https://api.open-meteo.com/v1/forecast?latitude=${lat}&longitude=${lon}&current=temperature_2m,relative_humidity_2m,wind_speed_10m,weather_code&timezone=auto`;
    const res = await fetch(url);
    const data = await res.json();
    const c = data.current;

    document.getElementById("weatherCity").textContent = label;
    document.getElementById("weatherTemp").textContent = `${Math.round(c.temperature_2m)}°C`;
    document.getElementById("weatherDesc").textContent = WEATHER_CODE_MAP[c.weather_code] || "Kondisi tidak diketahui";
    document.getElementById("weatherDetails").innerHTML = `
      <div><span>💧 Kelembapan</span><strong>${c.relative_humidity_2m}%</strong></div>
      <div><span>💨 Angin</span><strong>${Math.round(c.wind_speed_10m)} km/j</strong></div>
    `;
  } catch (err) {
    document.getElementById("weatherDesc").textContent = "Gagal memuat data cuaca. Coba lagi nanti.";
  }
}

async function searchWeatherByCity(city) {
  document.getElementById("weatherCity").textContent = `Mencari ${city}…`;
  document.getElementById("weatherDesc").textContent = "Mengambil data cuaca terkini…";
  const loc = await geocodeCity(city);
  if (!loc) {
    document.getElementById("weatherCity").textContent = "Kota tidak ditemukan";
    document.getElementById("weatherDesc").textContent = "Coba periksa ejaan nama kota.";
    return;
  }
  const label = loc.admin ? `${loc.name}, ${loc.admin}` : loc.name;
  fetchWeather(loc.lat, loc.lon, label);
}

function initWeather() {
  // Default: Semarang
  fetchWeather(-6.9667, 110.4167, "Semarang, Jawa Tengah");

  document.getElementById("searchWeatherBtn").addEventListener("click", () => {
    const val = document.getElementById("citySearch").value.trim();
    if (val) searchWeatherByCity(val);
  });

  document.getElementById("citySearch").addEventListener("keydown", (e) => {
    if (e.key === "Enter") {
      e.preventDefault();
      const val = e.target.value.trim();
      if (val) searchWeatherByCity(val);
    }
  });

  document.getElementById("locateBtn").addEventListener("click", () => {
    if (!navigator.geolocation) {
      alert("Geolokasi tidak didukung di perangkat ini.");
      return;
    }
    document.getElementById("weatherCity").textContent = "Mendeteksi lokasi Anda…";
    navigator.geolocation.getCurrentPosition(
      (pos) => fetchWeather(pos.coords.latitude, pos.coords.longitude, "Lokasi Saya"),
      () => {
        document.getElementById("weatherDesc").textContent = "Gagal mendapatkan lokasi. Coba cari kota secara manual.";
      }
    );
  });
}

/* ---------------- KALKULATOR JARAK TANAM ---------------- */
function initCalculator() {
  const select = document.getElementById("calcCommodity");
  select.innerHTML = Object.keys(JARAK_TANAM).map(n => `<option value="${n}">${n}</option>`).join("");

  document.getElementById("calcForm").addEventListener("submit", (e) => {
    e.preventDefault();
    hitungKalkulator();
  });

  hitungKalkulator();
}

function hitungKalkulator() {
  const commodity = document.getElementById("calcCommodity").value;
  const length = parseFloat(document.getElementById("landLength").value) || 0;
  const width = parseFloat(document.getElementById("landWidth").value) || 0;
  const reservePct = parseFloat(document.getElementById("reserveRate").value) || 0;

  const spec = JARAK_TANAM[commodity];
  const area = length * width;
  const plantsPerRow = Math.floor(length / spec.jarak);
  const rows = Math.floor(width / spec.jarak);
  const totalPlants = plantsPerRow * rows;
  const totalSeeds = Math.ceil(totalPlants * (1 + reservePct / 100));
  const totalPoles = spec.butuhTiang ? totalPlants : 0;

  document.getElementById("calcSpacingNote").textContent =
    `Jarak tanam standar ${commodity}: ${spec.jarak} m x ${spec.jarak} m.${spec.butuhTiang ? " Membutuhkan tiang panjat per tanaman." : " Tidak membutuhkan tiang panjat."}`;

  document.getElementById("resultPlants").textContent = `${totalPlants.toLocaleString("id-ID")} pohon`;
  document.getElementById("resultSeeds").textContent = `${totalSeeds.toLocaleString("id-ID")} bibit`;
  document.getElementById("resultPoles").textContent = spec.butuhTiang ? `${totalPoles.toLocaleString("id-ID")} tiang` : "Tidak perlu";
  document.getElementById("resultArea").textContent = `${area.toLocaleString("id-ID")} m²`;
}

/* ---------------- ASISTEN TANI (rule-based) ---------------- */
const FAQ_RULES = [
  { keys: ["harga", "berapa harga"], reply: () => {
      const list = HARGA_DATA.komoditas.map(k => `${k.nama}: Rp${k.harga.toLocaleString("id-ID")}/${k.satuan}`).join(", ");
      return `Harga per ${HARGA_DATA.tanggal}: ${list}.`;
    }
  },
  { keys: ["kapulaga"], reply: () => "Kapulaga cocok ditanam di awal musim hujan, naungan 40–60%, dan ketinggian 600–1200 mdpl. Jarak tanam standar 2 m x 2 m." },
  { keys: ["lada"], reply: () => "Lada butuh tiang panjat dan jarak tanam sekitar 2,5 m x 2,5 m. Cocok di lahan dengan drainase baik dan sinar matahari cukup." },
  { keys: ["pala"], reply: () => "Pala adalah tanaman tahunan berukuran besar, jarak tanam idealnya 9 m x 9 m, dan mulai berbuah setelah 5-7 tahun." },
  { keys: ["cengkeh"], reply: () => "Cengkeh membutuhkan jarak tanam sekitar 8 m x 8 m dan tumbuh optimal di dataran dengan curah hujan merata sepanjang tahun." },
  { keys: ["kayu manis", "kayumanis"], reply: () => "Kayu manis ditanam dengan jarak 3 m x 3 m dan kulit batangnya bisa dipanen mulai umur 7-10 tahun." },
  { keys: ["vanili"], reply: () => "Vanili adalah tanaman merambat yang butuh tiang panjat, jarak tanam 2,5 m x 2,5 m, dan penyerbukan dilakukan manual." },
  { keys: ["kunyit"], reply: () => "Kunyit ditanam dengan jarak rapat sekitar 40 cm x 40 cm dan bisa dipanen dalam 8-10 bulan." },
  { keys: ["pupuk"], reply: () => "Gunakan pupuk organik/kompos sebagai dasar, ditambah pupuk NPK sesuai fase tanaman. Sesuaikan dosis dengan hasil uji tanah jika memungkinkan." },
  { keys: ["hama", "penyakit"], reply: () => "Kendalikan hama dengan pemantauan rutin, sanitasi kebun, dan gunakan pestisida nabati sebelum beralih ke kimia bila diperlukan." },
  { keys: ["cuaca"], reply: () => "Cek widget cuaca di halaman ini untuk kondisi terkini di lokasi Anda — bisa membantu menentukan waktu tanam atau panen." },
  { keys: ["jual", "pasar"], reply: () => "Jual hasil panen ke koperasi tani, eksportir rempah, atau pasar induk terdekat. Bandingkan harga di panel Harga Komoditas sebelum menjual." }
];

function getBotReply(text) {
  const lower = text.toLowerCase();
  for (const rule of FAQ_RULES) {
    if (rule.keys.some(k => lower.includes(k))) return rule.reply();
  }
  return "Terima kasih atas pertanyaannya. Untuk saat ini saya bisa bantu soal harga komoditas, cuaca, jarak tanam, pupuk, hama, dan tips jual hasil panen rempah. Coba tanyakan salah satu topik itu ya.";
}

function appendChatMessage(container, text, sender) {
  const div = document.createElement("div");
  div.className = `chat-message ${sender}`;
  div.textContent = text;
  container.appendChild(div);
  container.scrollTop = container.scrollHeight;
}

function initChat() {
  const toggle = document.getElementById("chatToggle");
  const widget = document.getElementById("chatWidget");
  const closeBtn = document.getElementById("chatClose");
  const body = document.getElementById("chatBody");
  const input = document.getElementById("chatInput");
  const sendBtn = document.getElementById("chatSend");

  toggle.addEventListener("click", () => widget.classList.toggle("active"));
  closeBtn.addEventListener("click", () => widget.classList.remove("active"));

  function sendMessage() {
    const text = input.value.trim();
    if (!text) return;
    appendChatMessage(body, text, "user");
    input.value = "";
    setTimeout(() => {
      appendChatMessage(body, getBotReply(text), "bot");
    }, 350);
  }

  sendBtn.addEventListener("click", sendMessage);
  input.addEventListener("keydown", (e) => {
    if (e.key === "Enter") {
      e.preventDefault();
      sendMessage();
    }
  });
}

/* ---------------- INIT ---------------- */
document.addEventListener("DOMContentLoaded", () => {
  renderHarga();
  initWeather();
  initCalculator();
  initChat();
});

</script>
</body>
</html>

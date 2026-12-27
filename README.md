<div align="center">
  <a href="https://hannif1324.github.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
      <img alt="Hannif Risky — Full-Stack Software Engineer & Product Builder" src="./assets/hero-dark.svg" width="100%" />
    </picture>
  </a>
</div>

<br />

<div align="center">
  <a href="https://hannif1324.github.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/cta-portfolio-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/cta-portfolio-light.svg" />
      <img alt="Buka Portofolio Web Interaktif hannif1324.github.io" src="./assets/cta-portfolio-dark.svg" width="100%" />
    </picture>
  </a>
</div>

<br />

<div align="center">
  <a href="https://hannif1324.github.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/badge-web-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/badge-web-light.svg" />
      <img alt="Portofolio Web" src="./assets/badge-web-dark.svg" height="34" />
    </picture>
  </a>&nbsp;
  <a href="https://wa.me/628812125819">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/badge-wa-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/badge-wa-light.svg" />
      <img alt="WhatsApp 0881-2125-819" src="./assets/badge-wa-dark.svg" height="34" />
    </picture>
  </a>&nbsp;
  <a href="mailto:infohanns@gmail.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/badge-email-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/badge-email-light.svg" />
      <img alt="Email infohanns@gmail.com" src="./assets/badge-email-dark.svg" height="34" />
    </picture>
  </a>&nbsp;
  <a href="https://instagram.com/hanns.me">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/badge-ig-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/badge-ig-light.svg" />
      <img alt="Instagram @hanns.me" src="./assets/badge-ig-dark.svg" height="34" />
    </picture>
  </a>
</div>

---

### `01 /` Sistem Produksi &amp; Studi Kasus

> Sebagian besar sistem produksi &amp; klien berada di repositori **privat**. Berikut ringkasan 2 lapis (**dampak bisnis** untuk klien + **arsitektur teknis** untuk tim engineering).

| # | Sistem | Status | Ringkasan Dampak Bisnis &amp; Stack Inti |
| :-: | :--- | :---: | :--- |
| **01** | **KedaiMaster Multi-Tenant** | <code>Privat&nbsp;·&nbsp;Produksi</code> | Ekosistem POS &amp; manajemen kafe dengan isolasi data aman per tenant &amp; login terpusat.<br />`Java 21` · `Spring Boot 3` · `PostgreSQL (Schema/Tenant)` · `Keycloak SSO` · `React` · `MinIO` |
| **02** | **Kemplo.co** | <code>Privat&nbsp;·&nbsp;Produksi</code> | Media budaya, arsip audio kota, dan direktori tempat makan murah berbasis peta presisi.<br />`Astro SSR` · `React Islands` · `Spring Boot 3` · `PostGIS` · `Leaflet` · `Docker CI/CD` |
| **03** | **Yayasan SuaR Indonesia** | <code>Privat&nbsp;·&nbsp;Produksi</code> | Monorepo portal berita publik &amp; CMS redaksi cepat yang ramah perayapan Googlebot.<br />`SvelteKit 2 (SSR)` · `Java 21` · `Spring Boot 3` · `Flyway` · `PostgreSQL` · `MinIO S3` |
| **04** | **Aneka Eco Docs** | <code>Privat&nbsp;·&nbsp;Produksi</code> | Digitalisasi servis elektronik: antrean teknisi, form dinamis per merek, &amp; nota PDF resmi.<br />`React 19` · `Spring Boot 3` · `PostgreSQL 16` · `MinIO S3` · `Docsify` |
| **05** | **Yuks-Tuku &amp; KOLAMIQ** | <code>Privat&nbsp;·&nbsp;Produksi</code> | Marketplace produk UMKM lokal &amp; platform *smart fisheries* berbasis headless commerce.<br />`Astro SSR` · `React Islands` · `Shopizer Engine (Java)` · `Dual DB` · `Docker CI/CD` |
| **06** | **TAKAR (`akutansi`)** | <code>Kandidat&nbsp;Publik</code> | Asisten keuangan pribadi berbasis *zero-based budgeting* dengan pengingat perilaku belanja.<br />`Java 21` · `Spring Boot 3.3` · `PostgreSQL 16` · `Redis` · `React PWA` · `Docker` |

<details>
  <summary><strong>Lihat alur arsitektur lengkap (01–06)</strong></summary>
  <br />

  - **01 · KedaiMaster Multi-Tenant**: `Browser POS/Owner → Control Plane API → Keycloak SSO → Schema-per-Tenant PostgreSQL + MinIO S3`
  - **02 · Kemplo.co**: `Astro 7 SSR + React Islands → Spring Boot 3.3 REST API → PostGIS Spatial + MinIO + GitHub Actions VPS`
  - **03 · Yayasan SuaR Indonesia**: `SvelteKit 2 SSR → Spring Boot 3 (/api/v1) → Flyway Migrations → PostgreSQL + MinIO S3`
  - **04 · Aneka Eco Docs**: `React 19 UI → Spring Boot 3 API → PostgreSQL 16 + MinIO S3 → Official PDF Receipt Generator`
  - **05 · Yuks-Tuku &amp; KOLAMIQ**: `Headless Astro SSR + React → Shopizer Commerce Core (Java) → Dual DB (PostgreSQL / MySQL)`
  - **06 · TAKAR (`akutansi`)**: `React PWA + Tailwind → Java 21 / Spring Boot 3.3 → Redis Cache + PostgreSQL 16 → Docker CI/CD`
</details>

---

### `02 /` Arsitektur &amp; Stack Inti

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/stack-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/stack-light.svg" />
    <img alt="Arsitektur dan Stack Inti Hannif Risky" src="./assets/stack-dark.svg" width="100%" />
  </picture>
</div>

---

### `03 /` Lab Eksperimen &amp; Open Source

Eksplorasi teknis di luar aplikasi bisnis untuk komunitas dan R&amp;D pribadi:

- **Hand Mouse Gesture Suite** — Kontrol kursor &amp; klik lewat webcam dengan *anti-snapping tracking* (`Python` · `OpenCV` · `MediaPipe`)
- **Aika AI VTuber Assistant** — Asisten desktop VRM 3D dengan mode offline Ollama &amp; hybrid Gemini API + Edge-TTS (`FastAPI` · `Three.js`)
- **MLBB Tournament Overlay** — Overlay siaran turnamen real-time ringan berbasis WebSocket untuk OBS Studio (`TypeScript` · `WebSocket`)
- **Remotion 3D Video Engine** — Pipeline render video vertikal 9:16 terprogram dengan scene 3D (`Remotion` · `Three.js` · `TS`)
- **[`wa-bot-ku`](https://github.com/Hannif1324/wa-bot-ku) / WA Control** — Otomasi &amp; manajemen WhatsApp multi-device (`Node.js` · `Express` · `whatsapp-web.js` · `PostgreSQL`)

<br />

<div align="center">
  <a href="https://hannif1324.github.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
      <img alt="Kontak langsung Hannif Risky: infohanns@gmail.com, WA 0881-2125-819, IG @hanns.me" src="./assets/footer-dark.svg" width="100%" />
    </picture>
  </a>
</div>

<p align="center">
  <sub>Kontak teks cepat (mudah disalin): <a href="mailto:infohanns@gmail.com">infohanns@gmail.com</a> · <a href="https://wa.me/628812125819">WA 0881-2125-819</a> · <a href="https://instagram.com/hanns.me">IG @hanns.me</a> · <a href="https://hannif1324.github.io">hannif1324.github.io</a></sub>
</p>

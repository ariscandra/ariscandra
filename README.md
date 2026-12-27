<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg" />
    <img src="assets/hero-light.svg" alt="Aris Candra Muzaffar — I turn unclear briefs into interfaces people use" width="100%" />
  </picture>
</div>

<br />

I'm **Aris** (he/him, also **Arcan Mz** online) — an Information Systems student at **Universitas Mulawarman** in Samarinda, Indonesia. I sit between design and code: sketching flows, tightening hierarchy, and shipping web, mobile, and analytics interfaces that stay clean when the brief changes. Previously **Design Team Lead** for COMINFO at INFORSA (2025).

---

### Selected Work

#### [INFORSA STORE (`instore`)](https://github.com/ariscandra/instore) &nbsp;·&nbsp; `Team Capstone · Co-developer` &nbsp;·&nbsp; [Live App ↗](https://inforsastore.vercel.app)
- **Problem:** INFORSA UNMUL's entrepreneurship unit tracked custom apparel (*konveksi*) and device-repair orders through scattered chats with no live status visibility for customers.
- **Solution:** Full-stack order management platform with randomized ticket tracking, QRIS payment verification, role-based staff views, and a FastAPI AI assistant with fallback. I built the initial full-stack prototype, product/architecture specs, and cloud deployment setup (Vercel Services, Neon Postgres SSL, upload persistence, and SMTP `waitUntil`); teammates built the FastAPI AI service, SMTP flows, hardening, and data notebooks.
- **Stack:** `React 19` `Vite` `Tailwind CSS v4` `Radix UI` `Node.js` `Express 5` `PostgreSQL` `FastAPI` `Vercel`

#### [AtlasRetail EIS (`atlas-retail`)](https://github.com/ariscandra/atlas-retail) &nbsp;·&nbsp; `Project Lead` &nbsp;·&nbsp; [Live Demo ↗](https://atlas-retail-eis.vercel.app)
- **Problem:** Executives reviewing multi-table retail data needed strategic KPI visibility and anomaly alerts without sifting through raw spreadsheets.
- **Solution:** Read-only Executive Information System dashboard powered by a Star Schema CSV warehouse, featuring a single synchronized global filter, KPI exception mapping, and a 4-role RBAC demo gateway.
- **Stack:** `Next.js 16` `React 19` `TypeScript` `Tailwind CSS v4` `csv-parse` `Vercel`

#### [SaryPOS (`pa_pab`)](https://github.com/ariscandra/pa_pab) &nbsp;·&nbsp; `Project Lead` &nbsp;·&nbsp; [APK Releases ↗](https://github.com/ariscandra/pa_pab/releases)
- **Problem:** Sary Mart, an independent Samarinda retailer, needed a practical mobile POS and stock tracker with clear separation between owner and cashier access.
- **Solution:** Cross-platform Flutter POS backed by Supabase Auth & PostgreSQL, with barcode support, PDF receipt printing, activity logs, and v1.1.0 device sensors (product camera, best-effort GPS + Nominatim geocoding, and owner-only biometric login).
- **Stack:** `Flutter` `Dart` `GetX` `Supabase` `PostgreSQL` `PDF/Printing` `Geolocator` `Local Auth`

#### [Big Golf Driving Range (`pa_pbw_biggolf`)](https://github.com/ariscandra/pa_pbw_biggolf) &nbsp;·&nbsp; `Project Lead` &nbsp;·&nbsp; [Live Site ↗](https://big-golf.site)
- **Problem:** A local Samarinda driving range lacked a mobile-friendly site where visitors could check bays, pricing, location, and verified guest reviews in one place.
- **Solution:** Multi-page company profile and moderated-review web app built on native PHP MVC and MySQL, using Bootstrap 5 for responsive layout, Vue for interactive components, and a dedicated admin panel.
- **Stack:** `PHP (MVC)` `MySQL` `Vue.js` `Bootstrap 5`

#### [European Fashion Store DW (`bi-uts-dw-european-fashion-store`)](https://github.com/ariscandra/bi-uts-dw-european-fashion-store) &nbsp;·&nbsp; `Project Lead` &nbsp;·&nbsp; [Colab Notebook ↗](https://colab.research.google.com/drive/1CGMfDZrWjQG0U6nqavsL6oAuKqOZPkZD?usp=sharing)
- **Problem:** Raw multi-table e-commerce CSV datasets were fragmented and unready for direct BI reporting.
- **Solution:** Python and pandas ETL pipeline transforming 7 transactional tables into a validated Star Schema data warehouse (`dim_*` and `fact_sales`) that powers downstream analytics and `AtlasRetail`.
- **Stack:** `Python` `pandas` `Jupyter Notebook` `Star Schema` `ETL`

<sub>Also shipped: <a href="https://github.com/ariscandra/dealspot-prototype">DealSpot</a> (<a href="https://dealspot-prototype2.vercel.app">live UI prototype</a>, solo React + Vite) and <a href="https://github.com/ariscandra/EduShare">EduShare</a> (Java Swing + Hibernate + MySQL team desktop app).</sub>

---

### Stack & Craft

| Area | Tools |
| :--- | :--- |
| **Interface & Web** | TypeScript, JavaScript, React, Next.js, Vue.js, Vite, Tailwind CSS, Bootstrap 5, Radix UI, HTML/CSS |
| **Mobile** | Flutter, Dart, GetX, Provider, Supabase Flutter, Device Sensors (Camera, GPS, Biometrics) |
| **Backend & Data** | Node.js, Express, PHP (MVC), FastAPI, Python, pandas, PostgreSQL (Neon / Supabase), MySQL, Java (Hibernate / JPA) |
| **Design & Shipping** | Figma, Adobe Creative Cloud, Canva, Git/GitHub, Vercel, Render |

---

### GitHub Activity

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/activity-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/activity-light.svg" />
    <img src="assets/activity-light.svg" alt="GitHub public activity snapshot showing original public repository count, primary language distribution, and recently updated repositories" width="100%" />
  </picture>
</div>

---

### Contact

Open to UI/UX, front-end, and mobile collaborations — or just talking through an interface problem.

<p>
  <a href="https://www.linkedin.com/in/aris-candra-m-752767405">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/btn-linkedin-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="assets/btn-linkedin-light.svg" />
      <img src="assets/btn-linkedin-light.svg" alt="Connect with Aris on LinkedIn" height="38" />
    </picture>
  </a>
  &nbsp;
  <a href="mailto:candraris111@gmail.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/btn-email-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="assets/btn-email-light.svg" />
      <img src="assets/btn-email-light.svg" alt="Send an email to Aris" height="38" />
    </picture>
  </a>
</p>

# Marek Molenda — Portfolio

**Python Developer · Computer Science Student · Trójmiasto, Poland**
📧 marekkajetanmolenda@gmail.com · 💼 [LinkedIn](https://www.linkedin.com/in/marek-molenda-92364b263/) · 💻 [GitHub](https://github.com/Tassadar-private)

---

## About Me

I am a Computer Science student at the Polish-Japanese Academy of Information Technology and a Python developer with a focus on building practical, production-ready software. My work spans full-stack web development, cloud infrastructure, mobile applications, and machine learning — with a consistent emphasis on solving real problems rather than building for its own sake.

I am currently gaining professional experience as an intern in the Real Estate Division at BEST S.A., where I develop internal automation tools using Python. Alongside this, I actively pursue independent projects that allow me to work across the full development lifecycle — from architecture and backend logic through to deployment and infrastructure.

I am seeking opportunities where I can contribute meaningfully to ambitious engineering work while continuing to grow as a developer.

---

## Projects

### [Vulkaris Forge](https://github.com/Tassadar-private/Vulkaris-Forge)
*Python · Django · HTMX · PostgreSQL · Redis · Celery · GCP*

A full-stack personal life management system integrating seven modules — calendar, inventory, fitness tracking, macronutrient planning, recipes, shopping lists, and property/vehicle search — into a single cohesive platform. Notable engineering decisions include a meal-planning engine that matches recipes to daily macro targets, an inventory shortage-detection algorithm with automated notifications, and a Playwright-based scraper for real estate and automotive listings. The entire stack is deployed on GCP using Cloud Run, Cloud SQL, and Memorystore, with CI/CD via Cloud Build.

---

### [ForgeEye](https://github.com/Tassadar-private/ForgeEye)
*Flutter · FastAPI · Python · PostgreSQL · ONNX Runtime · Google Vision API · Gemini API · GCP · Docker*

A mobile application that helps users dispose of or resell items responsibly. The user photographs an object; a hybrid ML pipeline classifies it (Google Vision API as teacher, EfficientNet-B0 ONNX model as student), estimates its condition, and surfaces the nearest suitable disposal point using haversine geospatial matching. For reusable items, the Gemini API generates a Polish Allegro/OLX listing. The teacher/student architecture automatically collects Vision API labels as training data, enables side-by-side accuracy comparison, and graduates to zero-cost local inference once the ONNX model is ready. PySpark analytics aggregate scan data to Parquet. Dockerized with GitHub Actions CI (ruff, pytest, flutter analyze).

---

## Professional Experience

**BEST S.A. — Intern, Real Estate Division** *(Aug 2025 – Apr 2026)*

Developing internal Python tooling to automate data workflows across the department. Work includes Excel automation with Pandas and OpenPyXL, web scraping with Requests and BeautifulSoup, integration with TERYT (TERC/SIMC) geographic registers, and desktop utilities built with Tkinter and argparse.

---

## Tech Stack

**Languages & Frameworks:** Python, Django, FastAPI, HTMX, Flutter (Dart)

**Data & Databases:** PostgreSQL, MySQL, Redis, Pandas, NumPy, OpenPyXL

**ML & AI:** ONNX Runtime (EfficientNet-B0), Google Vision API, Gemini API

**Infrastructure & DevOps:** GCP (Cloud Run, Cloud SQL, Memorystore, Cloud Storage, Cloud Build), Docker, GitHub Actions CI, Celery

**Tooling:** Git, GitHub, Playwright, BeautifulSoup, Requests, PySpark, argparse, Tkinter

---

## Education & Certification

**Bachelor of Engineering in Computer Science** — Polish-Japanese Academy of Information Technology, 2025 – est. 2029 (Weekend Studies)

**[PCEP — Certified Entry-Level Python Programmer](https://pythoninstitute.org/pcep)** — OpenEDG Python Institute, February 2024

---

## Languages

English (B2) · German (B2) · Polish (Native)
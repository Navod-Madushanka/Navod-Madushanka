### Hi, I'm Navod Maithripala 👋

Full-stack software engineer in Sri Lanka · BEng (Hons) Software Engineering, GPA 3.8

I build software for real Sri Lankan problems: an offline-first POS for hardware shops, a kidney transplant compatibility system, and a tool that speeds up construction-site labour entry.

- **Main stack:** C# / ASP.NET Core · Python / FastAPI · TypeScript / React · Dart / Flutter · PostgreSQL · SQLite · Redis · Docker · GitHub Actions · Cloudflare
- **Also worked with:** Java / Spring Boot · React Native · Android · Firebase · MySQL · PHP

---

### Featured projects

#### Kadē: offline-first POS for Sri Lankan hardware shops
*Private repo, since it's a product in development. Happy to walk through the code in an interview.*

- The till keeps billing with no internet, no cloud and no valid login. Stock, cash and customer credit are folds over an append-only movement ledger, so terminals sync operations, never totals that could overwrite each other.
- Multi-tenant PostgreSQL 17 with row-level security, and a protobuf sync contract generated for both C# and Dart.
- Flutter Windows till, React PWA admin panel, ASP.NET Core (.NET 10) API, SQLite + SQLCipher on the till.
- Sinhala and English product search with shop-edited aliases; Sinhala receipts printed on thermal printers.
- 1,300+ automated tests, plus a deterministic simulation harness that injects network partitions, duplicated and reordered messages, and crashes.

#### Kidney Transplant Compatibility & Risk Assessment System
*Software Engineering Intern, Faculty of Engineering, University of Peradeniya (2026)*

- A 7-step clinical pipeline: ABO blood group, HLA mismatch, donor-specific antibodies (MFI), crossmatch, cPRA and LKDPI risk grading.
- On-premise AI extraction of HLA typing and 100+ row antibody charts from photos, with every value verified by a doctor.
- Paired kidney exchange module: two-way and three-way swaps and altruistic chains, solved with integer programming.
- FastAPI, PostgreSQL, Redis, Ollama (local vision model), Docker Compose, Caddy, JWT auth.

#### Labour Entry Assistant
*Built to speed up my own data-entry work at a Sri Lankan construction company*

- Checked, suggestion-driven labour entry that writes straight into the live Excel workbook, with a backup before the first write and undo for every change.
- Suggestions come from the month's own patterns (who works together, usual times, trade codes): no AI, no internet, results in milliseconds.
- A command language and SQL over the workbook for bulk changes, queued for review before anything is written.
- FastAPI + Excel COM (xlwings), React + TypeScript, SQLite audit log. Ships as a one-click Windows .exe built in GitHub Actions. 312 backend tests and 62 end-to-end scripts.

#### airouter: a zero-cost AI assistant

- Sends each question to the best free model (Groq, Gemini or a local Ollama model) and keeps every model under 90% of its quota.
- Rules first, a local classifier for unclear messages, and fallback chains when a model runs out of quota. Routing accuracy 36/40 on a golden test set; 208 tests.

### More projects

- [**Saddlebag**](https://github.com/Navod-Madushanka/Mod_Manager_RDR2): an RDR2 mod manager (C#, WPF) that checks the game folder against a clean snapshot before you go Online.
- [**Horse Personalities**](https://github.com/Navod-Madushanka/Horse_Personality_mod_RDR2): an RDR2 mod (C#) that gives every horse you own a hidden, breed-based personality.
- **WhatsApp CRM**: a multi-tenant CRM on Meta's Cloud API. React 18 + TypeScript frontend, with a [FastAPI + Celery backend](https://github.com/Navod-Madushanka/Meta-Integrated_WhatsApp_CRM_Backend).
- [**Forza Horizon 6 tuning calculator**](https://github.com/Navod-Madushanka/Forza_Horizon_Tuning_Calculator): a single-page tuning setup sheet in plain HTML and JavaScript.

---

### Contact

- 📫 maithripalanavod@gmail.com
- 💼 [LinkedIn]() <!-- paste your LinkedIn URL inside the () -->

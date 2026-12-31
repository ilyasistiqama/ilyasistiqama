# Ilyas Istiqama

**Full-Stack Web Developer · PHP & Laravel · Multi-Tenant SaaS**

Based in Surabaya, Indonesia. I build and maintain business applications from database design and REST APIs to user interfaces and production deployment.

[**Portfolio**](https://ilyasistiqama.id) · [**LinkedIn**](https://www.linkedin.com/in/muh-ilyas-istiqama) · [**Email**](mailto:ilyasistiqama@gmail.com)

Open to full-stack roles remotely or on-site in East Java or Central Sulawesi.

## Professional experience

**PT. Terik Indonesia Inside** · January 2025–present<br>
Joined as Web Programmer, became Full Stack Developer, and now serve as Staff IT. Started with **SITT**, an internal livestock information system that later became **SIMPe**. Lead SIMPe, a Laravel SaaS where farm teams can track livestock, feed stock, and finances, and record egg sales through a point-of-sale module. Built tenant data isolation to keep each farm's records separate, implemented subscription billing, and maintain the production stack on Ubuntu with Nginx, MySQL, and Supervisor-managed queue workers. Built the first web version of **TerikMart POS** and am now redesigning and continuing its web and Flutter mobile apps. Also help develop the company website. [SIMPe](https://simpe.id) · [Company website](https://terik.id)

**Freelance Web Developer** · May 2024–January 2025<br>
Continued **Synn Store**, an existing game top-up platform with a digital wallet, reseller management, and a REST API, working feature by feature. Worked remotely on tasks assigned by a colleague, who handled communication with the clients.

**CV. Mamorasoft** · Application Programmer · May 2022–April 2024<br>
Led development of **RMP** and **SERGIO** for Petrokimia Gresik. RMP handles approvals for employee rotations, transfers, and promotions. SERGIO lets employees submit innovations and track their review status. Both use Laravel and PostgreSQL.

## Selected projects

### Kirim Restu · Digital Invitations

A rental platform for digital invitations, live since December 2026. It has 150 designs for 14 occasions, from weddings to business openings. Customers build their own invitation with a live preview, then send each guest a personal link. It covers RSVPs, guest photos, QR check-in at the door, and an event planner with a budget and rundown.

I built all of it: the invitations, the customer panel, and the admin panel, starting from the database design. It runs on my own VPS.

**Stack:** AdonisJS, TypeScript, React, Inertia, Tailwind CSS, PostgreSQL

[**Live site**](https://kirimrestu.web.id)

[![Kirim Restu home page next to a wedding invitation on a phone](assets/projects/kirim-restu.webp)](https://kirimrestu.web.id)

### Buku Besar · Web & Android

A personal finance system built around the payday cycle. The web app holds budgets, accounts, mutual funds, gold, savings targets, and yearly reports. A Flutter app records daily spending offline and syncs when a connection is available. Recorded and actual balances are reconciled to show any surplus or deficit.

I built the web app, the sync API, and the Android app, and I run the server side on my own VPS. It includes two-factor login, a change history, and encrypted daily backups.

**Stack:** AdonisJS, TypeScript, React, Inertia, Tailwind CSS, PostgreSQL, Flutter, SQLite

![Buku Besar dashboard on the web next to the Android home screen, with fictional data and blurred figures](assets/projects/buku-besar.webp)

### Bareng Kaka · Android

An Android app that turns a 28-chapter English course for Indonesian speakers into short sessions, guided by Kaka the cockatoo. Each chapter ends with an exam: 17 of 20 answers must be right before the next one opens. Older material comes back every day or two, picked by a spaced-repetition scheduler. The app has its own keyboard, so the phone can't correct the spelling.

I built the app and its sync API. Lessons work offline, and progress syncs between phones through my own VPS. Before installing an update, the app checks that it carries the same signing key.

**Stack:** Flutter, Dart, Kotlin, SQLite, AdonisJS, TypeScript, PostgreSQL

![Three Bareng Kaka phone screens: a vocabulary question, the chapter tree, and a speaking exercise](assets/projects/bareng-kaka.webp)

### Keuangan Toko Setia Abadi

A bookkeeping app for a store with three divisions: Market, Store Operations, and Delivery. Staff record daily sales, receivables, supplier payables, cash, and bank positions. Dashboards, cash flow, and monthly reports are ready to print. Every change is logged with who made it, when, and the values before and after. I built it end to end as a freelance project.

**Stack:** AdonisJS, TypeScript, Vue 3, Inertia, Tailwind CSS, PostgreSQL, PWA

![Keuangan Toko Setia Abadi dashboard on desktop and mobile, with figures blurred](assets/projects/keuangan-setia-abadi.webp)

### TerikMart POS · Web & Mobile

A point-of-sale system for TerikMart egg stores. A Laravel backend serves a web admin and a REST API for a Flutter app used by cashiers, sales staff, couriers, and warehouse staff. It handles Cash, Transfer, and QRIS payments, Bluetooth thermal receipts, deliveries with photo and signature proof, FIFO stock, and stock transfers between branches.

I built the first version of the web app. As the project grew, I was entrusted with redesigning both the web and the mobile app and continuing their development. Recently I upgraded the backend to Laravel 13 and PHP 8.4 and split the API and web modules so both share the same business logic. I also built grade sorting for incoming stock, a supplier quality report with defect rates, and access limits for each branch.

**Stack:** Laravel, PHP, MySQL, REST API, Flutter, BLoC

![TerikMart POS dashboard on the web admin next to the redesigned mobile home screen, with figures blurred](assets/projects/terikmart-pos.webp)

### Dashboard VPS

A monitoring dashboard for the VPS that runs my own apps. It shows whether each app is up, when it was last backed up, server load, certificate and domain expiry, and signs of an intruder. When something is wrong, it gives the command that fixes or investigates it.

It also sends Telegram notes for every SSH login (with IP, location and provider), interactive sudo commands, and new open ports, services, cron jobs or sudo members, so the server stays watched while the laptop is off. The page runs only on my laptop and reads the server over SSH, so no new port or web address is exposed.

**Stack:** Node.js, JavaScript, Python, SSH

![Dashboard VPS showing healthy apps, recent backups, and server load, with fictional data](assets/projects/dashboard-vps.webp)

### UrusPDF

An installable PDF signing app with 26 companion tools, in Indonesian and English. Documents are processed on the device, and most tools keep working offline. Users can make scans searchable with Indonesian and English OCR, compare revisions side by side, and batch-sign files with reusable templates. A workflow tool runs merging, OCR, rotation, and watermarking in a single pass.

The signing editor maps signature placement from the screen to PDF coordinates so signatures land correctly on rotated pages. The repo includes unit tests and browser-based end-to-end tests for signing and the PDF tools.

**Stack:** React, TypeScript, pdf.js, pdf-lib, Tesseract.js, PWA

[**Live demo**](https://uruspdf.ilyasistiqama.id/) · [**Source code**](https://github.com/ilyasistiqama/pdfkit-id)

[![UrusPDF desktop signing workspace showing a signature placed on a made-up service agreement](assets/projects/uruspdf.webp)](https://uruspdf.ilyasistiqama.id/)

### Kalkulator HPP

An offline-capable pricing calculator for home-based food businesses. It calculates cost per unit, selling price at a target margin, and ingredient quantities for incoming orders. Built with React and TypeScript.

[**Live demo**](https://ilyasistiqama.github.io/COGS-Calculator/) · [**Source code**](https://github.com/ilyasistiqama/COGS-Calculator)

[![Kalkulator HPP mobile screens showing saved products and a price calculation for pandan buns](assets/projects/cogs-calculator.webp)](https://ilyasistiqama.github.io/COGS-Calculator/)

### Portfolio website

A bilingual portfolio with project write-ups and a detailed work history. Built with React, Vite, and Tailwind CSS, with prerendered pages for search indexing.

[**Portfolio**](https://ilyasistiqama.id)

[![Ilyas Istiqama's full-stack developer portfolio cover](assets/projects/portfolio.png)](https://ilyasistiqama.id)

### Mental Health Expert System

A bilingual, offline-capable educational project built with Vue 3. It demonstrates forward and backward chaining through early-screening questionnaires and signposts professional support.

[**Live demo**](https://ilyasistiqama.github.io/mental-health-expert-system/) · [**Source code**](https://github.com/ilyasistiqama/mental-health-expert-system)

[![Mental Health Expert System mobile screens showing the introduction and a screening question](assets/projects/mental-health-expert-system.webp)](https://ilyasistiqama.github.io/mental-health-expert-system/)

## Technical skills

| Area | Technologies |
| --- | --- |
| Backend | PHP, Laravel, AdonisJS, REST APIs |
| Frontend | JavaScript, TypeScript, React, Vue, Inertia, Tailwind CSS, Bootstrap, PWA |
| Mobile | Flutter, Dart |
| Databases | MySQL, PostgreSQL |
| Production | Ubuntu, Nginx, Supervisor, Git |
| AI tools | Claude Code, Command Code |

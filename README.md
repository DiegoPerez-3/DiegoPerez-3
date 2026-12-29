# Diego Javier Pérez

I build offline-first software in Mendoza, Argentina (UTC−3). Four businesses use my point-of-sale app.

[Portfolio (EN)](https://diegoperez-3.github.io/portfolio-v7/en/) · [Portfolio (ES)](https://diegoperez-3.github.io/portfolio-v7/) · [LinkedIn](https://www.linkedin.com/in/diego-javier-perez-84575a350/)

## [Pulso](https://github.com/DiegoPerez-3/Pulso) · Featured project

**[Watch the walkthrough · 54s](https://youtu.be/9SKa1s1etp8)** · [Source code](https://github.com/DiegoPerez-3/Pulso)

I built Pulso to track projects, deadlines and payments on Windows. It’s open source, works offline and has an optional AI assistant.

[![Watch the 54-second Pulso walkthrough. The Home screen shows deadlines, reminders and a shortcut to resume a checklist.](https://raw.githubusercontent.com/DiegoPerez-3/Pulso/530a50ca1a9664be177a9213785e59d73a175c4a/docs/portfolio/inicio.webp)](https://youtu.be/9SKa1s1etp8)

**React · TypeScript · Tauri · Rust · SQLite**

What if a payment is saved but the app never gets a response? I use request IDs and SQLite transactions so retrying the same payment won't record it twice.

[Architecture](https://github.com/DiegoPerez-3/Pulso/blob/main/README.en.md#architecture) · [Implementation](https://github.com/DiegoPerez-3/Pulso/blob/530a50ca1a9664be177a9213785e59d73a175c4a/src-tauri/src/finance/mod.rs#L179-L238) · [Regression test](https://github.com/DiegoPerez-3/Pulso/blob/530a50ca1a9664be177a9213785e59d73a175c4a/src-tauri/src/finance/tests.rs#L46-L91)

## Software in production

With [DeltaNube POS](https://diegoperez-3.github.io/portfolio-v7/en/#delta-pos), a cashier can record a sale and print a receipt even if the internet drops during checkout. I separated the local sale from the network request. The Windows app saves the sale in SQLite and queues the work that needs to sync.

In [Delta Nube Gastronomía](https://diegoperez-3.github.io/portfolio-v7/en/#delta-gastronomia), a pizza can have a different price and toppings on each half. I store both halves with the order so a menu edit between ordering and payment won't change the bill.

Both products have private source code. The links above include screenshots and implementation notes.

## Other public projects

- [Portfolio](https://github.com/DiegoPerez-3/portfolio-v7) — how I share project data across two languages and adapt motion to the visitor’s device.
- [AdoptMe API](https://github.com/DiegoPerez-3/Entrega-Backend-III-Perez/blob/main/test/integration/routes/adoption.router.test.js) — 12 integration tests for a Node.js and MongoDB coursework project, including a second attempt to adopt the same pet.
- [Fluffy Store](https://github.com/DiegoPerez-3/ProyectoFinal-Perez/blob/main/src/services/firestore.js) — a React coursework project where checkout verifies stock and writes the order in a single Firestore transaction.

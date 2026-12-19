# Diego Javier Pérez

Full-stack developer based in Mendoza, Argentina (UTC−3). I build retail and restaurant software with React, TypeScript and Node.js. I'm open to full-time remote roles.

[Portfolio in English](https://diegoperez-3.github.io/portfolio-v7/en/) · [Portfolio en español](https://diegoperez-3.github.io/portfolio-v7/) · [LinkedIn](https://www.linkedin.com/in/diego-javier-perez-84575a350/)

## What I work on

Four businesses use [DeltaNube POS](https://diegoperez-3.github.io/portfolio-v7/en/#delta-pos). If the internet drops during checkout, the cashier can still record a sale and print a receipt. I separated the local sale from the network request. The Windows app saves the sale in SQLite and queues the work that needs to sync.

In [Delta Nube Gastronomía](https://diegoperez-3.github.io/portfolio-v7/en/#delta-gastronomia), a pizza can have a different price and toppings on each half. I store both halves with the order so a menu edit between ordering and payment won't change the bill.

Both products have private source code. The links above include screenshots and implementation notes.

## Public code

- [Portfolio](https://github.com/DiegoPerez-3/portfolio-v7) — how I share project data across two languages and adapt motion to the visitor’s device.
- [AdoptMe API](https://github.com/DiegoPerez-3/Entrega-Backend-III-Perez/blob/main/test/integration/routes/adoption.router.test.js) — 12 integration tests for a Node.js and MongoDB coursework project, including a second attempt to adopt the same pet.
- [Fluffy Store](https://github.com/DiegoPerez-3/ProyectoFinal-Perez/blob/main/src/services/firestore.js) — a React coursework project where checkout verifies stock and writes the order in a single Firestore transaction.

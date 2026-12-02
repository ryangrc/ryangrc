# Hi, I'm Ryan Guilherme

Software developer · Business management systems and web applications

[Português (BR)](https://github.com/ryangrc/ryangrc/blob/main/README.md) | **English**

I'm studying **Systems Analysis and Development** and **Business Administration**. I build digital solutions for small businesses, bringing together an understanding of daily operations, data and web development.

My projects explore inventory, orders, purchasing and business indicators, alongside responsive interfaces and API integration. I use AI to support development while continuing to learn about architecture, authentication and databases.

## Featured projects

### Repor — Inventory, replenishment and purchasing

Business management system · Published application with authenticated access

Brings products, stock movements and purchasing into one place to help small businesses monitor inventory and identify replenishment needs.

[![Repor's public desktop sign-in screen, with blue branding and a login form](assets/repor-desktop.jpg)](https://repor-estoque.vercel.app)

**Technologies:** Next.js, React, TypeScript, Tailwind CSS, Turso/SQLite and Vercel.

[Open application](https://repor-estoque.vercel.app) · [Source code](https://github.com/ryangrc/repor-estoque)

<details>
<summary>Explore features, architecture and mobile view</summary>

- Products and categories, minimum and target stock levels, and stock movement history.
- Shopping lists and receipt confirmation that updates inventory.
- Administrator and collaborator roles with access permissions.
- Account activation invitations and password recovery by email, subject to email service configuration.
- HttpOnly sessions, CSRF protection, password hashing and audit logs.
- Remote Turso database, parameterized queries and transactional batches.

**Scope:** an inventory and purchasing system. This description does not imply a multi-tenant SaaS platform; isolation between businesses within a single installation has not been confirmed.

<img src="assets/repor-mobile.jpg" alt="Repor's mobile sign-in screen with email and password fields" width="300">

*Actual screenshots of the public sign-in page. The operational dashboard requires authentication.*

</details>

### PJ Burguer — Burger restaurant management

ERP / POS · Academic capstone project for a real business · Evolving toward full stack

Combines orders, recipes, inventory and financial information to support a small burger restaurant and connect sales with ingredient consumption and costs.

[![PJ Burguer's public desktop sign-in screen, with restaurant branding and a login form](assets/pj-burguer-desktop.jpg)](https://p-jotabuguer.vercel.app)

**Public source:** HTML, CSS and JavaScript; backend with Node.js, Express, PostgreSQL, JWT and Socket.IO.

[Open application](https://p-jotabuguer.vercel.app) · [Source code](https://github.com/ryangrc/p-jotabuguer)

<details>
<summary>Explore features and integration status</summary>

Implemented in the repository's frontend:

- Orders, sales, a digital menu and order status tracking.
- Products, ingredients and recipes with automatic ingredient deduction.
- Purchasing, stock movements and inventory alerts.
- Financial indicators, cost of goods sold, expenses and profit estimates.
- Administrator and operator roles, JSON backups and CSV exports.

**Evolving architecture:** the public frontend still uses `localStorage`. The repository includes an Express API with PostgreSQL, JWT authentication and Socket.IO event infrastructure; its migration plan describes gradual frontend integration.

**Deployment:** the application on Vercel has a different sign-in page from the repository version. Cross-device synchronization and the deployed database infrastructure have not been verified in an authenticated session. Neon is therefore not listed as a confirmed technology.

<img src="assets/pj-burguer-mobile.jpg" alt="PJ Burguer's mobile team sign-in screen" width="300">

*Actual screenshots of the public sign-in page, without orders, customer data or financial records.*

</details>

## More purpose-driven work

### Cidade Consciente — Urban information and participation

Academic team project · UN Sustainable Development Goal 11

An application with urban topic guides, search and a participation form. It explores React interfaces, integration with Brazil's IBGE locality API and browser-based persistence.

**Technologies:** React, Vite, JavaScript, Bootstrap, HTML and CSS.

**Current status:** implementation available in the repository. Suggestions remain in the browser; they are not sent to local government or shared with other users.

[Source and details](https://github.com/ryangrc/cidade_consiente_lgr) · [Actual project screenshots](https://github.com/ryangrc/cidade_consiente_lgr/tree/main/evidencias) · [Original HTML/CSS version](https://github.com/ryangrc/cidade-consiente)

## Business and technology

Studying both fields shapes my approach: understand everyday operations, organize the data and turn operational needs into useful software features.

- **Web applications:** interfaces, forms, state and API integration.
- **Business management:** inventory, purchasing, orders and indicators.
- **Continuous learning:** data modeling, authentication, testing and cloud deployment.

[Explore my repositories](https://github.com/ryangrc?tab=repositories)

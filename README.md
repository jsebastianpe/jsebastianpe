<div align="center">

<img src="assets/header.svg" alt="Juan Sebastián Pérez — Software Developer" width="100%"/>

**Ingeniero en Ciencia de Datos (plan de estudios completado, UNITEC) que construye aplicaciones web completas:**
modelado en PostgreSQL, APIs REST, interfaz y pruebas automatizadas, para negocios reales de Colombia.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/juan-sebasti%C3%A1n-p%C3%A9rez-jaramillo-032a0b2a4)
[![Email](https://img.shields.io/badge/jspj0403@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jspj0403@gmail.com)

<img src="assets/stack.svg" alt="Tecnologías" width="100%"/>

</div>

<img src="assets/divider.svg" alt="" width="100%"/>

## 🚀 Proyectos destacados

### 🥬 [Sistema de gestión comercial — Fruver La Calidad](https://github.com/jsebastianpe/Sistema-inventario-Fruver-La-Calidad)
Proyecto para un cliente real: inventario con lotes y vencimientos, compras con costo real, ventas, punto de venta por
peso y reportes. **Integra precios mayoristas del DANE (SIPSA)** con un proceso automático diario para sugerir precios.

- API REST con roles, auditoría y transacciones idempotentes
- 100+ pruebas automatizadas (pytest) + pruebas de navegador (Playwright)
- Despliegue con Docker Compose, Caddy (HTTPS) y respaldos de PostgreSQL

`Python` `FastAPI` `SQLAlchemy 2` `Alembic` `PostgreSQL` `APScheduler` `Docker` `pytest` `Playwright`

### 💈 [Luxurybarber — Plataforma de reservas para barberías](https://github.com/jsebastianpe/Luxurybarber)
Reserva 24/7 en 4 pasos con disponibilidad en tiempo real y bloqueo de dobles reservas. Panel interno por roles con
agenda, caja, inventario, comisiones y reportes. **Multitenant**: varias barberías aisladas en una sola instalación.

- Aislamiento de datos con Row-Level Security de PostgreSQL y restricción anti-solape de citas
- Verificación OTP e integración con WhatsApp Cloud API
- 130+ pruebas automatizadas (agenda, seguridad y multitenant)

`Python` `Django` `PostgreSQL / SQLite` `HTMX` `Alpine.js` `Tailwind CSS`

### ☕ Am Bú Coffee — E-commerce de café de especialidad
Tienda en línea completa para un negocio de café del Quindío, con **tienda, panel interno del equipo y backend** como tres piezas
independientes sobre PostgreSQL. Más de **290 commits** en un flujo de ramas, pull requests, revisión y CI obligatorio.

- **Pagos con Mercado Pago (Checkout Pro, API de Orders)**: tarjeta, PSE y cuotas. La tienda nunca ve datos de tarjeta; el estado del pago se consulta siempre al servidor de Mercado Pago, y el webhook firmado solo avisa qué orden revisar
- **Dashboard del equipo en tiempo real** (app React aparte, con sesión y roles propios): pedidos, envíos, clientes, boletín y mensajes que se actualizan solos y avisan al equipo de novedades
- **Backend en Node/Express con arquitectura por capas y dominio separado**: precios y totales calculados solo en el servidor, correo con *outbox* transaccional y candado de líder para tareas programadas
- **Seguridad y cumplimiento**: CAPTCHA (Cloudflare Turnstile), consultas SQL parametrizadas, auditoría de acciones, Habeas Data (Ley 1581 de 2012)
- **CI/CD**: GitHub Actions con pruebas, `npm audit`, Semgrep (SAST), Gitleaks (secretos), E2E en navegador real, prueba automática de respaldo y restauración, y Dependabot
- **Calidad**: más de **2.100 pruebas** en el backend (cobertura de líneas ≈ 97 %), Vitest en frontend y panel, Playwright de extremo a extremo
- **Decisiones documentadas** como ADR: migración de CRA a Vite, Mercado Pago como única pasarela, panel como app separada y esquema de BD con claves `bigint`

`JavaScript` `React` `Vite` `Node.js` `Express 5` `PostgreSQL` `Mercado Pago` `Jest` `Vitest` `Playwright` `GitHub Actions` `Semgrep`

> 🔒 Repositorio privado (proyecto de un cliente): con gusto hago una demostración del código y de la arquitectura en una entrevista.

<img src="assets/divider.svg" alt="" width="100%"/>

## 🛠️ Stack

| Área | Tecnologías |
|---|---|
| **Lenguajes** | Python · SQL · JavaScript · HTML · CSS |
| **Backend** | FastAPI · Django · Node.js / Express · APIs REST · autenticación y roles · pasarelas de pago (Mercado Pago) · outbox transaccional |
| **Datos** | PostgreSQL · SQLAlchemy · Alembic · modelado relacional · integración de datos públicos (DANE SIPSA) · tareas programadas (APScheduler) |
| **Frontend** | React · Vite · HTMX · Alpine.js · Tailwind CSS · JavaScript sin frameworks |
| **Calidad y DevOps** | pytest · Jest · Vitest · Playwright · Docker Compose · GitHub Actions (CI) · Semgrep · Gitleaks · Dependabot · ADR · Git / GitHub |
| **Productividad** | Desarrollo asistido por IA (Claude): defino requisitos y arquitectura, reviso y corrijo el código |

## 🎯 Lo que busco

Un rol de **Backend / Software Developer** o **Data Engineer**, en un equipo donde pueda aportar con
Python y SQL y seguir creciendo en ingeniería de datos, pipelines y buenas prácticas de producción.

<details>
<summary><b>🇺🇸 English summary</b></summary>

Software Developer from Colombia with a Data Science Engineering background (coursework completed). I build
full-stack web applications with **Python (FastAPI, Django), SQL/PostgreSQL and JavaScript**, always with automated
tests (pytest, Playwright) and Docker-based deployment. Highlights: a retail management system integrating
Colombia's official wholesale price data (DANE SIPSA), a multitenant booking platform with PostgreSQL Row-Level
Security, and a full e-commerce platform (storefront, real-time team dashboard, Mercado Pago payments with signed webhooks, 2,100+ backend tests and a CI pipeline with SAST and secret scanning). Open to remote **Junior Backend** or
**Junior Data Engineer** roles. Spanish: native · English: intermediate.

</details>

<div align="center">

<img src="assets/header.svg" alt="Juan Sebastián Pérez — Software Developer" width="100%"/>

**Ingeniero en Ciencia de Datos (plan de estudios completado, UNITEC) que construye aplicaciones web completas:**
modelado en PostgreSQL, APIs REST, interfaz y pruebas automatizadas, para negocios reales de Colombia.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/juan-sebasti%C3%A1n-p%C3%A9rez-jaramillo-032a0b2a4)
[![Email](https://img.shields.io/badge/jspj0403@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:jspj0403@gmail.com)

<img src="assets/stack.svg" alt="Tecnologías" width="100%"/>

</div>

<div align="center">

<table>
  <tr>
    <td align="center"><h3>3</h3><sub>aplicaciones completas<br/>con pruebas y despliegue</sub></td>
    <td align="center"><h3>2.100+</h3><sub>pruebas automatizadas<br/>en el backend de Am Bú</sub></td>
    <td align="center"><h3>~97 %</h3><sub>cobertura de líneas<br/>en ese backend</sub></td>
    <td align="center"><h3>290+</h3><sub>commits con ramas, PR<br/>y CI obligatorio</sub></td>
  </tr>
</table>

</div>

<img src="assets/divider.svg" alt="" width="100%"/>

## Proyectos destacados

### Am Bú Coffee · E-commerce de café de especialidad
<sub>`JavaScript` · `React` · `Vite` · `Node.js` · `Express 5` · `PostgreSQL` · `Mercado Pago` · `Jest` · `Vitest` · `Playwright` · `GitHub Actions` · `Semgrep`</sub>

Tienda en línea de un negocio de café del Quindío, formada por tres piezas independientes sobre PostgreSQL: **tienda, panel del equipo y backend**.

| | |
|---|---|
| **Pagos** | Mercado Pago (Checkout Pro y API de Orders) con tarjeta, PSE y cuotas. La tienda nunca ve datos de tarjeta y el estado del pago se consulta siempre a Mercado Pago; el webhook firmado solo avisa qué orden revisar. Verificado con simulador y pruebas automáticas |
| **Panel del equipo** | App React aparte, con sesión y roles propios. Pedidos, envíos, clientes, boletín y mensajes se actualizan en tiempo real y avisan de las novedades |
| **Backend** | Capas y dominio separado. El servidor calcula precios y totales, el correo sale por un *outbox* transaccional y un candado de líder evita que las tareas programadas se ejecuten dos veces |
| **Seguridad** | CAPTCHA con Cloudflare Turnstile, SQL parametrizado, auditoría de acciones y cumplimiento de Habeas Data (Ley 1581 de 2012) |
| **CI/CD** | GitHub Actions con pruebas, `npm audit`, Semgrep (SAST), Gitleaks (secretos), E2E en navegador real, prueba de respaldo y restauración, y Dependabot |
| **Pruebas** | Más de 2.100 en el backend, Vitest en tienda y panel, y Playwright de extremo a extremo |
| **Decisiones** | Documentadas en ADR: migración de Create React App a Vite, Mercado Pago como única pasarela, panel como app separada y claves `bigint` en la base de datos |

### Fruver La Calidad · Gestión comercial para un negocio real
<sub>`Python` · `FastAPI` · `SQLAlchemy 2` · `Alembic` · `PostgreSQL` · `APScheduler` · `Docker` · `pytest` · `Playwright`</sub>

Sistema de inventario, compras, ventas y punto de venta por peso para una frutería. **Sugiere precios a partir de los precios mayoristas oficiales del DANE (SIPSA)**, que consulta cada día de forma automática.

| | |
|---|---|
| **API** | REST con roles, auditoría y transacciones idempotentes: un reintento nunca duplica una venta |
| **Inventario** | Control por lotes y vencimientos, y compras con costo real |
| **Pruebas** | Más de 100 con pytest, además de pruebas de navegador con Playwright |
| **Despliegue** | Docker Compose, HTTPS con Caddy y respaldos de PostgreSQL |

### Luxurybarber · Reservas para barberías, multitenant
<sub>`Python` · `Django` · `PostgreSQL` · `HTMX` · `Alpine.js` · `Tailwind CSS`</sub>

Reserva en 4 pasos, a cualquier hora, con disponibilidad en tiempo real y un panel interno por roles con agenda, caja, inventario, comisiones y reportes. Varias barberías conviven aisladas en una sola instalación.

| | |
|---|---|
| **Aislamiento** | Row-Level Security de PostgreSQL entre barberías |
| **Integridad** | Restricción en la base de datos que impide solapar citas: las dobles reservas son imposibles |
| **Integraciones** | Verificación por OTP y WhatsApp Cloud API |
| **Pruebas** | Más de 130, de agenda, seguridad y multitenant |

> Los repositorios de estos proyectos son privados. Con gusto muestro el código y la arquitectura en una entrevista.

<img src="assets/divider.svg" alt="" width="100%"/>

## Stack

| Área | Tecnologías |
|---|---|
| **Lenguajes** | Python · SQL · JavaScript · HTML · CSS |
| **Backend** | FastAPI · Django · Node.js y Express · APIs REST · autenticación y roles · pagos (Mercado Pago) · outbox transaccional |
| **Datos** | PostgreSQL · SQLAlchemy · Alembic · modelado relacional · datos públicos (DANE SIPSA) · tareas programadas (APScheduler) |
| **Frontend** | React · Vite · HTMX · Alpine.js · Tailwind CSS |
| **Calidad y DevOps** | pytest · Jest · Vitest · Playwright · Docker Compose · GitHub Actions · Semgrep · Gitleaks · Dependabot · ADR · Git y GitHub |
| **Productividad** | Desarrollo asistido por IA (Claude): yo defino requisitos y arquitectura, y reviso y corrijo el código |

## Lo que busco

Un rol de **Backend, Software Developer o Data Engineer** en un equipo donde pueda aportar con Python y SQL, y seguir creciendo en ingeniería de datos, pipelines y buenas prácticas de producción.

<details>
<summary><b>English summary</b></summary>

<br/>

Software Developer from Colombia with a Data Science Engineering background (coursework completed). I build full-stack web applications with **Python (FastAPI, Django), SQL/PostgreSQL and JavaScript**, always with automated tests (pytest, Playwright) and Docker-based deployment.

Highlights:
- A retail management system that suggests prices from Colombia's official wholesale price data (DANE SIPSA).
- A multitenant booking platform with PostgreSQL Row-Level Security.
- A full e-commerce platform: storefront, real-time team dashboard, Mercado Pago payments with signed webhooks, 2,100+ backend tests and a CI pipeline with SAST and secret scanning.

Open to remote **Junior Backend** or **Junior Data Engineer** roles. Spanish: native · English: intermediate.

</details>

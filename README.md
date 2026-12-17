<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
    <img alt="Gino Piersigilli — Backend & Full-Stack Engineer · Cybersecurity · Founder @ Nodaven" src="./assets/banner-dark.svg" width="100%" />
  </picture>
</div>

<br />

<div align="center">
  <a href="https://www.linkedin.com/in/ginopiersigilli/">
    <img src="https://img.shields.io/badge/LinkedIn-0D1117?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  &nbsp;
  <a href="mailto:ginopiersigilli@gmail.com">
    <img src="https://img.shields.io/badge/Email-0D1117?style=for-the-badge&logo=gmail&logoColor=10B981" alt="Email" />
  </a>
  &nbsp;
  <img src="https://img.shields.io/badge/Founder-Nodaven-10B981?style=for-the-badge&labelColor=0D1117" alt="Founder at Nodaven" />
</div>

<br />

### About

I'm a **Backend & Full-Stack Software Engineer** based in Córdoba, Argentina, focused on **distributed systems, cybersecurity (AppSec), and reliable software architecture**.

- **Founder @ Nodaven** — Building a software studio dedicated to custom web platforms, scalable APIs, and security-first backend engineering.
- **Cybersecurity Focus** — Applying secure-by-design practices (OIDC/JWT, RBAC/IDOR prevention, signed webhooks, SAST/SCA pipelines) while deepening offensive security & Linux systems fundamentals.
- **Academic Background** — Systems Engineering student at **UTN FRC** *(Systems Analyst degree, 2027)*.

---

### Selected Engineering Work

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/GinoPiersigilli/Backend-Mascotas">Backend-Mascotas</a></h4>
      <p>Production-style distributed microservices backend for animal shelter adoption workflows and donation processing.</p>
      <ul>
        <li><strong>Architecture:</strong> 3 isolated services behind a reactive Spring Cloud Gateway, schema-per-service PostgreSQL 17 with Flyway, Resilience4j, and ShedLock.</li>
        <li><strong>Security:</strong> Strict Keycloak OIDC/JWT validation, RBAC/IDOR enforcement, constant-time HMAC-SHA256 Mercado Pago webhooks, and CodeQL / Trivy / gitleaks CI.</li>
        <li><strong>Verification:</strong> 249 unit &amp; slice tests (90.5% line coverage), Testcontainers integration tests, ArchUnit, and an 8-container E2E smoke suite.</li>
      </ul>
      <p><sub><code>Java 21</code> · <code>Spring Boot 3.5</code> · <code>PostgreSQL 17</code> · <code>Keycloak</code> · <code>Docker</code></sub></p>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/GinoPiersigilli/Reservas">Reservas</a></h4>
      <p>Full-stack university classroom booking platform designed for UTN FRC's registrar office.</p>
      <ul>
        <li><strong>Concurrency &amp; Integrity:</strong> Prevents double bookings at the database level, stress-tested and verified under 100 concurrent requests.</li>
        <li><strong>Security &amp; Quality:</strong> Automated CI pipeline with security scanning and end-to-end validation.</li>
        <li><strong>Verification:</strong> 424 automated tests covering API logic, persistence constraints, and Playwright E2E flows.</li>
      </ul>
      <p><sub><code>React</code> · <code>Node.js</code> · <code>Express</code> · <code>PostgreSQL</code> · <code>Playwright</code> · <code>Docker</code></sub></p>
    </td>
  </tr>
</table>

---

### Core Stack & Security Toolkit

| Domain | Technologies & Practices |
| :--- | :--- |
| **Backend & Systems** | `Java 21` · `Spring Boot 3.5` · `Spring Cloud Gateway` · `Node.js` · `Express` · `Resilience4j` · `Linux` |
| **Cybersecurity & AppSec** | `Keycloak (OIDC / OAuth2 / JWT)` · `RBAC / IDOR Hardening` · `HMAC-SHA256` · `CodeQL` · `Trivy` · `gitleaks` · `Networking` |
| **Scripting & Automation** | `Python` *(security tooling & automation)* · `Bash` · `GitHub Actions` |
| **Frontend & Data** | `React` · `JavaScript / TypeScript` · `PostgreSQL 17` · `MySQL` · `Flyway` · `Docker` · `Testcontainers` · `Playwright` |

---

### Work With Me

- **Need custom software or a secure backend?** Let's talk about your project through **Nodaven**.
- **Hiring for Backend, Full-Stack, or Security-focused Engineering?** I'm open to selective technical roles where architecture quality and security matter.

<div align="center">
  <br />
  <sub>
    <strong>Gino Piersigilli</strong> · Córdoba, Argentina ·
    <a href="mailto:ginopiersigilli@gmail.com">ginopiersigilli@gmail.com</a> ·
    <a href="https://www.linkedin.com/in/ginopiersigilli/">LinkedIn</a>
  </sub>
</div>

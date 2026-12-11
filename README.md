<div align="center">

# 🛡️ Pipeline CI/CD Local: DevSecOps con OWASP Dependency-Check, SonarQube & React

[![Estado del Pipeline](https://img.shields.io/badge/Pipeline-Operativo%20%26%20Funcional-2ea44f?style=for-the-badge&logo=githubactions&logoColor=white)](../../actions)
[![Runner](https://img.shields.io/badge/Runner-Self--Hosted%20Windows%20X64-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#-requisitos-y-entorno-local)
[![OWASP Dependency-Check](https://img.shields.io/badge/OWASP%20Dependency--Check-SCA%20%7C%20CVSS-d73a49?style=for-the-badge&logo=owasp&logoColor=white)](#-etapas-del-pipeline)
[![SonarQube](https://img.shields.io/badge/SonarQube-SAST%20%26%20Quality%20Gate-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white)](#-etapas-del-pipeline)
[![Node.js](https://img.shields.io/badge/Node.js-v20-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](#-requisitos-y-entorno-local)
[![React](https://img.shields.io/badge/Frontend-Create%20React%20App-61DAFB?style=for-the-badge&logo=react&logoColor=black)](#-arquitectura-del-flujo)
[![Deploy](https://img.shields.io/badge/Deploy-GitHub%20Pages-222222?style=for-the-badge&logo=githubpages&logoColor=white)](#-despliegue-en-github-pages)

**Análisis de Composición de Software (SCA), análisis estático y Quality Gate con SonarQube, resguardo local de reportes y despliegue continuo en GitHub Pages sobre runner self-hosted en Windows.**

</div>

---

## 📌 Descripción General

Este proyecto implementa un flujo **DevSecOps** de Integración Continua y Despliegue Continuo (**CI/CD**) ejecutado sobre un **runner `self-hosted` en Windows (`[self-hosted, Windows, X64]`)**.

El workflow encadena tres etapas secuenciales (**`dependency-check` → `sonarqube` → `build-and-deploy`**) para auditar las dependencias del proyecto, evaluar la calidad y seguridad del código fuente con **SonarQube** (incluyendo espera del **Quality Gate**), conservar los reportes **HTML** y **JSON** de Dependency-Check en disco local y publicar la compilación de **Create React App** en la rama `gh-pages` para **GitHub Pages**.

> [!IMPORTANT]
> **Puertas de Calidad y Seguridad (*Quality & Security Gates*):** El job `sonarqube` depende de `dependency-check`, y el job `build-and-deploy` depende de ambos (`needs: [dependency-check, sonarqube]`). Si falla el escaneo/umbral de Dependency-Check o no se supera el Quality Gate de SonarQube, se emite una alerta en consola y se detiene el despliegue a **GitHub Pages**. *(Nota: en la configuración actual del workflow, cuando no existe `dependency-check-suppressions.xml`, `--failOnCVSS` está configurado en `10` para pruebas de flujo completo; ajustalo a `7` para bloquear vulnerabilidades Altas y Críticas con CVSS ≥ 7.0).*

---

## 🔄 Arquitectura del Flujo

```mermaid
flowchart TD
    A[🚀 Push a main o workflow_dispatch] --> B[💻 Runner Self-Hosted Windows X64]
    B --> C[📦 Job 1: dependency-check<br/>Checkout + Node 20 + npm ci]
    C --> D[🔍 OWASP Dependency-Check<br/>Reportes HTML y JSON]

    D -. "if: always()" .-> E[(📂 Copia Local<br/>C:\ReportesDC\dependencycheck_sonarqube_react)]
    D -- "❌ Falla / Umbral" --> F[🚨 Alerta ::error:: en GitHub Actions]
    D -- "✅ Superado" --> G[🔎 Job 2: sonarqube<br/>Checkout fetch-depth: 0 + npm ci]

    G --> H[📊 SonarQube Scan<br/>-Dsonar.qualitygate.wait=true]
    H -- "❌ Falla / Quality Gate" --> I[🚨 Alerta Calidad/Seguridad]
    H -- "✅ Quality Gate OK" --> J[⚛️ Job 3: build-and-deploy<br/>npm run build]

    J --> K[🌐 Publicar ./build en rama gh-pages<br/>peaceiris/actions-gh-pages@v4]
    K --> L[🟢 Sitio Actualizado en GitHub Pages]

    F --> M[🛑 Pipeline Detenido]
    I --> M

    style A fill:#1f6feb,stroke:#58a6ff,color:#fff
    style D fill:#9e6a03,stroke:#d29922,color:#fff
    style H fill:#1b6ca8,stroke:#58a6ff,color:#fff
    style F fill:#b62324,stroke:#f85149,color:#fff
    style I fill:#b62324,stroke:#f85149,color:#fff
    style M fill:#b62324,stroke:#f85149,color:#fff
    style E fill:#30363d,stroke:#8b949e,color:#fff
    style L fill:#238636,stroke:#3fb950,color:#fff

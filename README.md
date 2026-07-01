# 🧪 Plan de Pruebas y Reporte de Defectos - FacturaBot

Ecosistema de pruebas manuales, análisis de regresión y auditoría de base de datos para la plataforma web **[FacturaBot](https://facturabot.dsalvo-digital.com/)**, una solución inteligente de procesamiento de comprobantes basada en IA.

## 📊 Resumen Ejecutivo del Sprint

* **Total de Casos de Prueba:** 14
* **Casos Ejecutados:** 14 (100% de cobertura)
* **Pasados (Passed):** 12 (85.7%)
* **Fallados (Failed):** 2 (14.3%)

### 🐛 Tablero de Defectos (Bugs)

| ID Bug | Título del Defecto | Severidad | Prioridad | Estado Actual |
| :--- | :--- | :--- | :--- | :--- |
| **BUG-001** | Congelamiento de UI por desborde de `max_file_uploads` en servidor. | 💥 Crítica | 🎯 Alta | 🔴 Abierto |
| **BUG-002** | Ausencia de Focus Trap en modal (Foco se escapa al fondo). | ⚠️ Menor | 🎯 Media | 🔴 Abierto |

---

## 🛠️ Alcance de las Pruebas Realizadas

Se diseñó y ejecutó una matriz de 14 casos que cubren los siguientes enfoques de calidad:
1. **Pruebas de Humo (Smoke Testing):** Validación de flujos críticos de punta a punta (E2E).
2. **Validación de Formularios y Archivos:** Control de extensiones (.pdf, .jpg, .png), obligatoriedad de campos y manejo de errores dinámicos.
3. **Usabilidad y Responsividad:** Simulación de dispositivos móviles mediante DevTools.
4. **Accesibilidad Web (a11y):** Verificación de navegación por teclado (`Tab`) y control de foco en componentes emergentes.
5. **Auditoría Técnica y Backend:** Monitoreo de tráfico de red (simulación *Offline* / *Timeouts*) y verificación de persistencia en base de datos relacional de WordPress (`wp_posts`) mediante consultas SQL nativas en phpMyAdmin.

---

## 📋 Documentación Completa del Proyecto

Toda la estrategia del Test Plan, las matrices cruzadas y los criterios de aceptación detallados se encuentran centralizados en nuestro espacio de gestión:

👉 [Acceder al espacio del proyecto en Notion](https://app.notion.com/p/Casos-de-Prueba-38fab510210a8091a7beff5baf49997d?source=copy_link)

---

## 👥 Tecnologías y Herramientas Utilizadas
* **Gestión y Documentación:** Notion (Test Plan, Test Cases, Bug Log).
* **Entorno de Pruebas:** Google Chrome DevTools (Network Emulation, Device Toolbar).
* **Auditoría de Datos:** phpMyAdmin (MySQL / SQL Engine).

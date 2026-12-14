# Entrega Examen — Studio Ash

* **Emprendimiento:** Studio Ash — Lashes • Brows • Beauty
* **URL publicada en producción:** [https://studioash.infinityfree.me/](https://studioash.infinityfree.me/)
* **Camino seleccionado:** Camino 1 — Tema de bloques **Twenty Twenty-Five** personalizado mediante el Editor del Sitio (Full Site Editing), tomando como referencia el prototipo diseñado en Google Stitch.

---

## Comparativa: Prototipo vs. Sitio Publicado

### Prototipo inicial (Stitch)
![Prototipo Stitch](./capturas/captura/capturas/PrototipoStitch.png)

### Sitio final publicado en producción
![Home publicado](./capturas/captura/capturas/02-home-publicado.png)

---

## Evidencias de Entorno Local y Producción

### Entorno local (LocalWP)
* **Estado del entorno local:** El sitio fue maquetado inicialmente en entorno local (LocalWP) antes de migrarlo a InfinityFree. Al intentar levantar el servicio local para esta captura final presentó un error de arranque de servicios en Windows, quedando pendiente de revisión técnica; se adjunta el respaldo completo exportado directamente desde producción.

### Sitio en producción y respaldo
* **Hosting:** InfinityFree (`https://studioash.infinityfree.me/`)
* **Copia de seguridad:** Generada el 14 de diciembre de 2026 con **All-in-One WP Migration** (`studioash-infinityfree-me-20261214-163850-4ow9p6tvrmb0.wpress`, 192.28 MB).

![Producción y respaldo](./capturas/captura/capturas/backups.png)

---

## Auditoría Lighthouse en modo Móvil

Medición realizada el **14 de diciembre de 2026** sobre `https://studioash.infinityfree.me/`:

* **Rendimiento (Performance):** 82 / 100 *(Nota: obtuvo 82/100 debido a la redirección de seguridad inicial `?i=1` → `?i=2` y los tiempos de respuesta propios del servidor gratuito InfinityFree).*
* **Accesibilidad (Accessibility):** 100 / 100
* **Prácticas recomendadas (Best Practices):** 100 / 100
* **SEO:** 100 / 100

![Lighthouse móvil](./capturas/captura/capturas/05-lighthouse-movil.png)

---

## Reflexión Final

Desarrollar el sitio web de **Studio Ash** bajo el Camino 1 utilizando el editor de bloques de **Twenty Twenty-Five** permitió trasladar la identidad visual elegante del prototipo en Stitch a un sitio real, autoadministrable y adaptado a dispositivos móviles. Durante el proceso se priorizó la **prueba de los 5 segundos** en la portada —integrando el logotipo, una propuesta de valor clara sobre extensiones de pestañas, lifting y diseño de cejas, y un botón de **Agendar Cita** con alto contraste—, además de separar la navegación principal en la cabecera y los enlaces legales (Política de Privacidad y Política de Cookies) en el pie de página.

El mayor aprendizaje técnico estuvo en la optimización de accesibilidad, textos alternativos (`alt`) y SEO on-page con **Rank Math SEO**, logrando puntajes de **100/100** en Accesibilidad, Prácticas recomendadas y SEO en Lighthouse móvil, junto con una gestión responsable de respaldos mediante **All-in-One WP Migration** y seguridad con **Loginizer**.

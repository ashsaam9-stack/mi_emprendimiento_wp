# Entrega Final del Examen — Studio Ash

* **Emprendimiento:** Studio Ash — Lashes · Brows · Beauty
* **Sitio en producción:** https://studioash.infinityfree.me/
* **Repositorio:** https://github.com/ashsaam9-stack/mi_emprendimiento_wp
* **Fecha de entrega:** 13 de diciembre de 2026

---

## 1. Camino elegido

Elegí el **Camino B — Desde cero (creación completa)**, partiendo desde la definición conceptual del emprendimiento **Studio Ash** (estudio de estética facial enfocado en extensiones de pestañas, lash lifting y depilación hindú) hasta el diseño de su identidad visual, prototipado inicial con IA en Stitch, construcción en entorno local con WordPress y publicación final en hosting gratuito (InfinityFree).

---

## 2. Prototipo en Stitch vs. Home publicado en WordPress

### Prototipo inicial (Stitch)
[Subir pantallazo del prototipo diseñado en Stitch aquí — ej. `![Prototipo Stitch](./capturas/01-prototipo-stitch.png)`]

### Sitio final publicado en producción (`studioash.infinityfree.me`)
[Subir pantallazo de la portada publicada en studioash.infinityfree.me aquí — ej. `![Home publicado](./capturas/02-home-publicado.png)`]

### Principales ajustes realizados al pasar del prototipo a WordPress
* **Hero y contraste del botón:** En el diseño original el botón *Agendar Cita* iba sobre la imagen oscura, pero al llevarlo a bloques de WordPress tapaba parcialmente la tipografía del logo (`LASHES · BROWS · BEAUTY`). Decidí ubicarlo en una franja limpia inmediatamente debajo del banner principal para asegurar lectura inmediata en menos de 5 segundos y evitar recortes en celular.
* **Jerarquía de servicios:** Estructuré los tres servicios principales (*Extensiones de pestañas*, *Lash Lifting* y *Depilación Hindú*) en tres columnas equilibradas con fotografía real, descripción breve y enlace directo a la página de detalle.
* **Accesibilidad y limpieza estructural:** Eliminé bloques vacíos residuales de la plantilla y redacté textos alternativos (`alt`) descriptivos para cada imagen de portada, además de enlazar las políticas legales reales en el pie de página.

---

## 3. Evidencias técnicas: Local, Producción y Lighthouse (Móvil)

### Entorno local (LocalWP)
[Subir pantallazo de LocalWP corriendo el proyecto en localhost aquí — ej. `![Entorno Local](./capturas/03-localwp.png)`]

### Sitio en producción y respaldo (InfinityFree + All-in-One WP Migration)
* **URL pública activa:** https://studioash.infinityfree.me/
* **Copia de seguridad generada:** Respaldo completo creado desde WordPress con *All-in-One WP Migration* (13 de diciembre de 2026).

[Subir pantallazo del sitio en producción / panel de respaldo aquí — ej. `![Producción y respaldo](./capturas/04-produccion-respaldo.png)`]

### Auditoría Lighthouse en modo Móvil (con fecha)
* **URL auditada:** `https://studioash.infinityfree.me/`
* **Fecha de medición:** 13 de diciembre de 2026
* **Resultados obtenidos:**
  * **Rendimiento (Performance):** `[Completa con tu puntaje, ej. 89]` / 100
  * **Accesibilidad (Accessibility):** `[Completa con tu puntaje, ej. 95]` / 100
  * **Prácticas recomendadas (Best Practices):** `[Completa con tu puntaje, ej. 96]` / 100
  * **SEO:** `[Completa con tu puntaje, ej. 100]` / 100

[Subir pantallazo completo de Lighthouse en modo Móvil donde se vea la URL y la fecha aquí — ej. `![Lighthouse móvil](./capturas/05-lighthouse-movil.png)`]

---

## 4. Reflexión final (12 líneas)

Construir el sitio web de **Studio Ash** desde cero me permitió comprender que diseñar una web real va mucho más allá de elegir colores bonitos o pedirle texto a una inteligencia artificial. El uso de Stitch y asistentes de IA aceleró enormemente la etapa inicial de ideación, estructura y redacción base, pero cada entrega requirió revisión crítica y adaptación manual para responder a la realidad de mi emprendimiento. Durante el proceso descubrí cómo pequeñas decisiones técnicas —como sacar el botón *Agendar Cita* de encima del banner para no tapar el logo, escribir textos alternativos descriptivos en las fotografías o ajustar las políticas de privacidad y cookies al funcionamiento real del formulario de contacto— marcan la diferencia en usabilidad, accesibilidad y confianza para una clienta. También aprendí a resolver problemas concretos propios del editor de bloques de WordPress, como patrones bloqueados, enlaces de administración mal pegados en el pie de página y limpieza de bloques vacíos que afectaban la presentación visual. Trabajar primero en entorno local y luego migrar a InfinityFree me dio seguridad para probar cambios sin miedo a romper el sitio publicado y entender la importancia de mantener copias de seguridad actualizadas. Finalmente, auditar el sitio en versión móvil con Lighthouse confirmó que cada detalle técnico influye en la experiencia real de quien visita la página desde el teléfono. Hoy me quedo con un sitio funcional, coherente con la identidad de Studio Ash y con la capacidad de mantenerlo y mejorarlo de forma autónoma.

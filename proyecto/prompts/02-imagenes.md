# Bitácora IA — Optimización de Imágenes y Textos Alternativos (`alt`)

## Iteración 1: Redacción de textos alternativos (`alt`) para SEO y Accesibilidad

### Prompt
Genera textos alternativos (`alt`) descriptivos, naturales y orientados a accesibilidad y SEO local para las fotografías del sitio web de Studio Ash (banner principal, fotografía del espacio/estudio, extensión de pestañas efecto natural, lifting de pestañas y diseño de cejas). Evita relleno de palabras clave.

### Qué respondió
Entregó una lista de atributos `alt` que comenzaban todos con la frase repetitiva *"Imagen de Studio Ash mostrando..."* e incluían listas de palabras clave separadas por comas (*"pestañas, cejas, belleza, estética, oferta"*).

### Qué corregí o rechacé, y por qué
* **Rechacé** las fórmulas genéricas como *"Imagen de..."* porque los lectores de pantalla ya anuncian que el elemento es una imagen, y eliminé las listas de palabras clave (keyword stuffing) que penalizan el SEO.
* **Corregí** cada texto `alt` en el editor de bloques de WordPress para describir concretamente el contenido visual útil para la clienta (por ejemplo: *"Resultado de extensiones de pestañas efecto natural realizadas en Studio Ash"* y *"Cabina de atención privada y equipada en Studio Ash"*).

---

## Iteración 2: Formato y peso de archivos gráficos

### Prompt
¿Qué dimensiones y formatos debo usar para subir el banner principal y las fotos de servicios en WordPress sobre un hosting gratuito para no afectar el rendimiento móvil?

### Qué respondió
Recomendó convertir las fotografías a formato **WebP** o **JPEG optimizado**, limitar el ancho máximo del banner a 1600 px y las tarjetas de servicios a 800 px, manteniendo cada archivo por debajo de 150 KB.

### Qué corregí o rechacé, y por qué
* **Acepté** la optimización de dimensiones y compresión antes de subir los recursos a la biblioteca de medios de WordPress, evitando imágenes sin comprimir de cámara que ralentizaran la carga inicial en InfinityFree.

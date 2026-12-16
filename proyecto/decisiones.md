## ⭐ Mi tema (destacado)

- *Camino elegido:* Camino 1 (Tema oficial de WordPress gratuito)
- *Nombre del tema:* Twenty Twenty-Five
- *Enlace de origen:* https://es.wordpress.org/themes/twentytwentyfive/
- *Versión:* 1.0
- *Probado hasta:* WordPress 6.7+
- *Licencia / Costo:* Gratuito (GPLv2, incluido por defecto en WordPress, sin versiones Pro ni constructores externos)
- *Compatibilidad / Soporte:* Editor de Bloques (Full Site Editing), diseño responsivo móvil nativo, cuadrículas de catálogo/galería y formularios mediante bloques estándar.
- *Justificación:* Elegí Twenty Twenty-Five porque es un tema oficial, liviano y basado en Full Site Editing (FSE), lo que me permite replicar la estructura clara de mi prototipo de Stitch sin instalar constructores pesados como Elementor. Además, mantiene un rendimiento óptimo en el hosting gratuito (InfinityFree) y facilita la lectura en celular mediante una paleta pastel con buen contraste.

# Decisiones Técnicas — Studio Ash

- *Nombre del tema implementado:* Twenty Twenty-Five (adaptación personalizada de la identidad visual de Studio Ash mediante Editor del Sitio / Full Site Editing, aplicando el Plan B frente al tema inicial studio-ash-theme).
- *Tipo:* Tema de bloques estructurado adaptado a la identidad visual de la marca (paleta pastel/rosada, tipografía elegante y encabezados/pies de página globales personalizados).
- *Justificación:* Inicialmente se proyectó un tema codificado desde cero (studio-ash-theme), pero en aplicación del *Plan B* de la Sección 4 se optó por adaptar el tema oficial de bloques *Twenty Twenty-Five*. Esto permitió garantizar la correcta integración de las 5 páginas, el responsive móvil y los plugins activos sin comprometer la fecha de entrega del Checkpoint, manteniendo fielmente la estética definida para Studio Ash.
- *Carta Gantt simplificada:*
  - *5 al 10 de Noviembre:* Investigación y elección de plugins / Creación de estructura base.
  - *11 al 17 de Noviembre:* Activación de Plan B en tema estructurado, personalización visual e integración de las 5 páginas y entradas de blog.
  - *18 de Noviembre:* *Checkpoint (Entrega intermedia).*
  - *19 al 24 de Noviembre:* Pruebas finales, optimización de caché/SEO y ajustes estéticos.
  - *25 de Noviembre:* *Entrega final y publicación del sitio.*

## 4. Plan B / Gestión de Riesgos (5 pts)

- *Incompatibilidad o mal funcionamiento de un plugin:* Desactivar el plugin afectado y mantener o reemplazar por una alternativa estable y compatible (aplicado manteniendo *WPForms Lite* frente a *Contact Form 7* debido a la restricción de versión de WordPress en el servidor, además de incorporar *W3 Total Cache*).
- *Demora en la codificación desde cero del tema:* Utilizar un tema base estructurado (*Twenty Twenty-Five*) y adaptarlo mediante Full Site Editing para asegurar la entrega a tiempo manteniendo la identidad visual (aplicado para el Checkpoint).
- *Caída del servidor gratuito o pérdida de cambios:* Generar copias de seguridad periódicas completas en formato `.wpress` mediante *All-in-One WP Migration and Backup* y respaldar la documentación en este repositorio de GitHub.

## 5. Cambios respecto de la Sumativa 2

Respecto a la planificación inicial presentada en la Sumativa 2, se mantuvieron intactos la estructura de 5 páginas de la Fase 1 (Inicio, Contacto, Servicios, Sobre mí y Blog), la identidad visual de Studio Ash y los plugins de formularios (*WPForms Lite*), SEO (*Rank Math SEO*) y seguridad (*Loginizer*). Sin embargo, se realizaron tres ajustes técnicos clave tras probar la implementación real en el servidor:

1. *Cambio de tema:* Se activó el Plan B reemplazando el tema personalizado desde cero (studio-ash-theme) por el tema de bloques *Twenty Twenty-Five*, adaptado con Full Site Editing (FSE) a la paleta pastel/rosada y tipografía de la marca.
2. *Cambio en respaldos:* Se reemplazó *UpdraftPlus* por *All-in-One WP Migration and Backup*, ya que permite exportar toda la base de datos, tema y medios en un único archivo `.wpress` de forma más estable dentro del hosting gratuito (InfinityFree).
3. *Cambio en optimización/caché:* Se incorporó *W3 Total Cache* para mejorar los tiempos de respuesta del servidor gratuito.

## 6. Decisión: Continuar o Pivotear

*Decisión: CONTINUAR* con la propuesta de valor, el público objetivo y la arquitectura actual de *Studio Ash*.

*Evidencia que respalda la decisión:*
- El sitio ya se encuentra operativo en producción (https://studioash.infinityfree.me) con las 5 páginas principales publicadas y 3 artículos de blog reales enfocados en el cuidado y elección de servicios de cejas y pestañas.
- La adaptación sobre *Twenty Twenty-Five* permitió cumplir con los plazos del Checkpoint sin sacrificar la identidad visual de la marca ni la visualización móvil.
- Los 5 plugins esenciales (formulario de contacto con *WPForms Lite*, SEO local con *Rank Math SEO*, seguridad con *Loginizer*, caché con *W3 Total Cache* y respaldo completo `.wpress` con *All-in-One WP Migration and Backup*) funcionan de manera estable y coherente en producción.

## ⭐ Extra : Catálogo de servicios y fichas de tratamiento

- *Mejora elegida:* Catálogo visual de servicios de estética (extensiones de pestañas, lash lifting, diseño de cejas y kits de cuidado) con precios, duración y fichas detalladas de cuidados posteriores y políticas de reserva.
- *Por qué es importante para mi emprendimiento:* En Studio Ash las clientas necesitan conocer la duración exacta de cada sesión, el valor en CLP, el abono requerido y los cuidados previos antes de agendar. Tener un catálogo estructurado con fichas claras reduce dudas repetitivas por WhatsApp y aumenta la conversión de reservas confirmadas.

## Incidente técnico y recuperación (previo a la 3.ª entrega)

- *Qué ocurrió:* El día anterior a la tercera entrega se produjo un bloqueo en la instalación de WordPress que impidió acceder con normalidad al sitio y puso en riesgo el avance construido hasta ese momento.
- *Cómo se resolvió:* Con apoyo de la docente durante la revisión, se logró recuperar la estructura y el contenido de las páginas principales en WordPress. Posteriormente, realicé manualmente el reacomodo de los bloques en el editor, la reincorporación y optimización de las imágenes del emprendimiento y la verificación de los enlaces y políticas en el pie de página.
- *Aprendizaje y medida preventiva:* Este inconveniente evidenció los riesgos operativos de trabajar en un CMS sin respaldos frecuentes, por lo que para la entrega final se generó una copia de seguridad completa mediante *All-in-One WP Migration* y se documentó el estado tanto en entorno local como en producción.

## Incidente de sincronización Local–Producción y mejoras finales (16 de diciembre)

- *Qué ocurrió:* Por una confusión inicial en el flujo de trabajo, realicé los avances directamente en el servidor de producción (`https://studioash.infinityfree.me`) sin trabajar previamente en el entorno Local. Al abrir Local para generar las evidencias del examen, noté que los últimos cambios del sitio no se reflejaban.
- *Cómo se resolvió:* El miércoles 16 de diciembre de 2026 a las 10:00 AM realicé una videollamada por Google Meet con la docente, quien me guió para sincronizar ambos entornos exportando una copia de seguridad desde producción con **All-in-One WP Migration** e importándola en Local.
- *Ajustes aplicados en la página de inicio (Home):* Durante la misma instancia, la profesora me sugirió mejoras puntuales en la estructura y llamado a la acción de la portada —como reemplazar un botón suelto por una sección de cierre con título, texto de invitación a agendar y botones claros hacia los servicios—, las cuales fueron implementadas y verificadas antes de generar el respaldo definitivo.

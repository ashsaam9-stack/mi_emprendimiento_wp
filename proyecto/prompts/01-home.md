# Bitácora IA — Estructura y Diseño de Portada (`Home`)

## Iteración 1: Jerarquía del Hero y Prueba de los 5 Segundos

### Prompt
Actúa como diseñador UX/UI especializado en sitios de estética y belleza en WordPress con el tema Twenty Twenty-Five. Necesito estructurar la portada (Home) de Studio Ash (especializado en extensiones de pestañas, lifting y diseño de cejas) para que supere la prueba de los 5 segundos en celular, mostrando identidad visual, qué ofrece el estudio y un llamado a la acción claro para agendar cita.

### Qué respondió
Propuso un diseño con banner superior de alto impacto con el logotipo en tonos rosa dorado sobre fondo oscuro, seguido de un titular H1 largo con tres párrafos descriptivos antes del botón de reserva, una grilla de 4 columnas de servicios y un menú superior que incluía enlaces de políticas legales.

### Qué corregí o rechacé, y por qué
* **Rechacé** poner tres párrafos largos antes del botón porque en pantallas móviles desplazaba el llamado a la acción (*Agendar Cita*) fuera de la primera vista. Lo sintetizé en una única propuesta de valor directa: *"Extensiones de pestañas, lifting y diseño de cejas personalizados en un espacio íntimo y seguro."*
* **Corregí** el menú de la cabecera: la IA había mezclado enlaces legales arriba; moví *Política de Privacidad* y *Política de Cookies* exclusivamente al pie de página (`Footer`) y dejé en el `Header` solo las secciones principales (*Inicio, Sobre mi, Servicios, Blog, Contacto*).

---

## Iteración 2: Contraste y Accesibilidad del Botón Principal

### Prompt
Revisa la accesibilidad visual de mi portada en Studio Ash: tengo un botón "Agendar Cita" con fondo negro y texto rosa oscuro, y quiero asegurar contraste AA tanto en móvil como en escritorio.

### Qué respondió
Indicó que el texto rosa oscuro sobre fondo negro no alcanza el ratio mínimo de contraste WCAG AA (4.5:1) y recomendó cambiar el texto a blanco puro (`#FFFFFF`) sobre el botón oscuro o invertir el botón a fondo rosa claro con texto negro.

### Qué corregí o rechacé, y por qué
* **Acepté** cambiar el color de texto del botón **Agendar Cita** a blanco puro (`#FFFFFF`) manteniendo el fondo oscuro elegante de la marca, logrando máxima legibilidad sin alterar la paleta visual del banner y alcanzando **100/100 en Accesibilidad** en Lighthouse.

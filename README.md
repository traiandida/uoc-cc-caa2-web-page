# UOC Cloud Computing - CAA2 Demo Page

Página web de demostración para generar carga representativa en entornos cloud computing.

**Desarrollado por:** Traian Dida

## Contenido del Proyecto

### Archivos Principales

- **index.html** - Página principal con contenido complejo (múltiples secciones, imágenes, formularios)
- **styles.css** - Estilos CSS con animaciones, gradientes y diseño responsive
- **script.js** - JavaScript interactivo con animaciones, efectos y simulación de carga
- **README.md** - Documentación del proyecto

### Características de la Página

#### Secciones Incluidas
1. **Header/Navigation** - Menú de navegación sticky con logo
2. **Hero Section** - Sección principal con imagen y llamada a la acción
3. **About Section** - 4 tarjetas con información sobre cloud computing
4. **Services Section** - 3 servicios detallados (IaaS, PaaS, SaaS)
5. **Gallery Section** - Galería de 6 imágenes con efecto hover
6. **Stats Section** - Contadores animados con estadísticas
7. **Contact Section** - Formulario de contacto funcional
8. **Footer** - Pie de página con enlaces y información

#### Características Técnicas para Generar Carga

**HTML (Complejidad Estructural)**
- Múltiples secciones anidadas
- 18+ imágenes para cargar
- Formularios interactivos
- Estructura semántica completa

**CSS (Carga de Renderizado)**
- Gradientes complejos
- Animaciones CSS
- Transiciones suaves
- Efectos de sombra y transformaciones
- Diseño responsive con media queries
- Grid y Flexbox layouts

**JavaScript (Procesamiento del Navegador)**
- Intersection Observers para animaciones
- Event listeners múltiples
- Animaciones de contadores
- Efectos parallax
- Manipulación del DOM
- Simulación de actividad continua
- Performance monitoring

## Instrucciones de Uso

### Paso 1: Verificar las Imágenes

**Imágenes necesarias (18 total):**
- logo.png
- hero-image.png
- cloud-icon1.png, cloud-icon2.png, cloud-icon3.png, cloud-icon4.png
- service1.png, service2.png, service3.png
- gallery1.png, gallery2.png, gallery3.png, gallery4.png, gallery5.png, gallery6.png
- email-icon.png, phone-icon.png, location-icon.png

### Paso 2: Ejecutar la Página

1. Abre `index.html` en tu navegador
2. La página debería cargar con todas las funcionalidades activas

### Paso 3: Desplegar en la Nube

Para desplegar en tu servicio cloud (AWS, Azure, GCP, etc.):

```bash
# Asegúrate de que la estructura es:
.
├── index.html
├── styles.css
├── script.js
├── README.md
└── images/
    ├── logo.png
    ├── hero-image.png
    ├── cloud-icon1.png
    ├── ... (resto de imágenes)
```

## Pruebas de Carga

Esta página está diseñada para generar diferentes tipos de carga:

### Carga de Red
- 18 imágenes (total aprox. 500KB - 2MB dependiendo de la resolución)
- 1 archivo CSS
- 1 archivo JavaScript
- Total: ~20-25 peticiones HTTP

### Carga de CPU
- Animaciones de contadores
- Efectos parallax en scroll
- Observers múltiples
- Cálculos matemáticos en background

### Carga de Renderizado
- Múltiples elementos con sombras y gradientes
- Animaciones CSS continuas
- Transformaciones en hover
- Reflows por scroll events

### Carga de Memoria
- Event listeners activos
- Observers del DOM
- Caché de elementos
- Estado del formulario

## Monitorización

Abre la consola del navegador (F12) para ver:
- Tiempo de carga de la página
- Número total de recursos cargados
- Cantidad de imágenes
- Mensajes de debug

## Optimizaciones Posibles (Para Pruebas)

Si necesitas **aumentar** la carga:
1. Duplica las imágenes en la galería
2. Añade más secciones al HTML
3. Incrementa la frecuencia de `generateActivity()` en script.js
4. Añade más animaciones CSS

Si necesitas **reducir** la carga:
1. Reduce el número de imágenes en la galería
2. Comenta las animaciones en script.js
3. Simplifica los gradientes en CSS
4. Usa lazy loading más agresivo

## Compatibilidad

- ✅ Chrome/Edge (Chromium)
- ✅ Firefox
- ✅ Safari
- ✅ Dispositivos móviles (responsive)

## Tecnologías Utilizadas

- HTML5
- CSS3 (Grid, Flexbox, Animations)
- JavaScript ES6+
- Intersection Observer API
- Performance API

## Licencia

Proyecto educativo para UOC - Cloud Computing CAA2

---

**Nota**: Este proyecto está diseñado específicamente para generar carga representativa en entornos cloud computing con fines educativos y de testing.
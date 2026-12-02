<h1 align="center">🏛️ Portal Ciudadano · Municipio de La Matanza</h1>

<p align="center">
  <strong>Prototipo web interactivo de gestión de reclamos vecinales, información útil y novedades comunitarias.</strong><br>
  Proyecto académico desarrollado para la materia <em>Visualizaciones e Interfaces</em> — Tecnicatura en Desarrollo Web (UNLaM).
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Leaflet_v1.9.4-199900?style=for-the-badge&logo=leaflet&logoColor=white" alt="Leaflet" />
  <img src="https://img.shields.io/badge/OpenStreetMap-7EBC6F?style=for-the-badge&logo=openstreetmap&logoColor=white" alt="OpenStreetMap" />
  <img src="https://img.shields.io/badge/Swiper_v11-6332F6?style=for-the-badge&logo=swiper&logoColor=white" alt="Swiper.js" />
</p>

<p align="center">
  <a href="https://uriel-eduardo-frias.github.io/visualizaciones-Grupo6/html/index.html" target="_blank">
    <img src="https://img.shields.io/badge/🌐_Ver_Demo_en_Vivo-0F172A?style=for-the-badge" alt="Demo en vivo" />
  </a>
</p>

---

## 📸 Vista Previa

> 🚧 *Capturas de pantalla próximamente.*

---

## ✨ Funcionalidades Principales

- **🏠 Página de inicio institucional:** Bienvenida al portal, carrusel dinámico con imágenes del Centro de Operaciones y Monitoreo (COM) y accesos rápidos a servicios esenciales.
- **📍 Gestión de reclamos vecinales con mapa:** Formulario para reportar incidentes barriales (*baches, luminarias, basurales, semáforos*, etc.) con **validación geográfica poligonal dentro del partido de La Matanza**, autocompletado de dirección y selección directa sobre mapa interactivo.
- **🖼️ Imágenes de referencia y adjuntos:** Asignación visual automática por categoría y soporte para adjuntar fotografías propias al reclamo.
- **🔎 Seguimiento y estado de reclamos:** Consulta de reclamos propios y comunitarios con filtros, buscador y detalle paso a paso de su avance.
- **🚑 Información útil y emergencias:** Directorio de líneas de urgencia y centros de atención directa al vecino.
- **📰 Noticias y comunidad:** Portal de novedades sobre salud, prevención y actividades municipales.
- **🔐 Acceso de demostración:** Registro, inicio de sesión y gestión de perfil simulados en el navegador mediante `localStorage` / `sessionStorage`, con vistas diferenciadas entre usuario público y autenticado.
- **📱 Diseño adaptable:** Interfaz responsiva optimizada para celulares, tablets y escritorio.

---

## 🛠️ Tecnologías y Librerías

| Tecnología / Librería | Uso en el proyecto |
| :--- | :--- |
| **HTML5 & CSS3** | Maquetación semántica, variables CSS institucionales (`:root`) y diseño responsive sin frameworks pesados. |
| **JavaScript (Vanilla)** | Manejo de estado local en el navegador, validaciones de formularios, filtros y renderizado dinámico. |
| **Leaflet (v1.9.4)** | Renderizado de mapas interactivos, marcadores personalizados y delimitación poligonal del partido de La Matanza. |
| **OpenStreetMap / Nominatim** | Capas cartográficas y geocodificación / autocompletado de direcciones. |
| **Swiper.js (v11)** | Carrusel interactivo responsive con soporte táctil, autoplay y transiciones fluidas. |

---

## 📂 Estructura del Proyecto

```text
visualizaciones-Grupo6/
├── css/
│   ├── styles.css              # Estilos base y variables institucionales
│   ├── header-footer.css       # Componentes de navegación pública y autenticada
│   ├── acceso.css              # Estilos de login, registro y perfil
│   └── mejoras.css             # Ajustes visuales y responsivos
├── html/
│   ├── index.html              # Portada pública
│   ├── index2.html             # Portada con sesión iniciada
│   ├── reclamos.html           # Listado público de reclamos comunitarios
│   ├── reclamos2.html          # Listado autenticado de reclamos comunitarios
│   ├── nuevo-reclamo2.html     # Formulario interactivo con mapa Leaflet
│   ├── reclamo-registrado2.html# Confirmación de carga de reclamo
│   ├── mis-reclamos.html       # Vista de reclamos propios (pública)
│   ├── mis-reclamos2.html      # Gestión de reclamos propios (autenticada)
│   ├── detalles-reclamo.html   # Detalle y trazabilidad de estado
│   ├── informacion-util.html   # Teléfonos de emergencia y centros (pública)
│   ├── informacion-util2.html  # Teléfonos de emergencia y centros (autenticada)
│   ├── noticias_comunidad.html # Novedades barriales (pública)
│   ├── noticias_comunidad2.html# Novedades barriales (autenticada)
│   ├── contacto.html           # Canales de atención (pública)
│   ├── contacto2.html          # Canales de atención (autenticada)
│   ├── preguntas-frecuentes.html
│   ├── preguntas-frecuentes2.html
│   ├── login.html              # Inicio de sesión de demostración
│   ├── registrarse.html        # Registro de cuenta de demostración
│   └── perfil.html             # Gestión de datos del usuario
├── img/
│   └── reclamos/               # Imágenes de referencia por categoría de incidente
└── js/
    ├── carrusel.js             # Inicialización y configuración de Swiper.js
    ├── auth.js                 # Control de sesión en storage y redirecciones
    ├── mapas.js                # Configuración de Leaflet, OSM y polígono de La Matanza
    ├── mis-reclamos.js         # Filtrado y gestión de reclamos del usuario
    ├── seguimiento-reclamo.js  # Lógica de búsqueda y estados
    ├── detalle-reclamo.js      # Renderizado de vista detallada
    ├── noticias.js             # Lógica de la sección de novedades
    ├── telefonos.js            # Directorio de emergencias
    ├── contacto.js             # Validación del formulario de contacto
    └── perfil.js               # Edición de datos del perfil
```

---

## 🚀 Cómo ejecutarlo localmente

1. Cloná el repositorio:
   ```bash
   git clone [https://github.com/Uriel-Eduardo-Frias/visualizaciones-Grupo6.git](https://github.com/Uriel-Eduardo-Frias/visualizaciones-Grupo6.git)
   ```
2. Abrí la carpeta en **Visual Studio Code** y ejecutá `html/index.html` con la extensión **Live Server** (o abrilo directamente en tu navegador).
3. *Nota:* Se requiere conexión a internet para cargar las capas cartográficas de **OpenStreetMap**, las consultas de **Nominatim** y las librerías externas por CDN.

---

> [!NOTE]
> **Alcance del prototipo:** Este proyecto es una aplicación web estática con fines académicos. El registro e inicio de sesión simulan la autenticación almacenando datos temporalmente en el navegador (`localStorage` / `sessionStorage`), sin servidor backend ni base de datos persistente.

---

## 👥 Equipo — Grupo 6 (UNLaM)

Proyecto desarrollado de forma colaborativa para la materia *Visualizaciones e Interfaces*:

- **Uriel Eduardo Frias** — [@Uriel-Eduardo-Frias](https://github.com/Uriel-Eduardo-Frias)
- **Nancy Tejerina** — [@NancyTejerina](https://github.com/NancyTejerina)
- **Julian Susik** — [@JulianSusik](https://github.com/JulianSusik)
- **joselinkgm** — [@joselinkgm](https://github.com/joselinkgm)
- **Juan-ib21** — [@Juan-ib21](https://github.com/Juan-ib21)

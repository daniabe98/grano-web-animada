# East Crema Grain

East Crema Grain es una página web animada de una cafetería de especialidad, desarrollada como parte de una práctica de Diseño de Interfaces cuyo objetivo es trabajar el control de versiones con Git y GitHub.

Durante el desarrollo del proyecto se han utilizado Conventional Commits, Keep a Changelog y versionado semántico con el objetivo de mantener un historial de cambios organizado y facilitar el seguimiento de las distintas versiones del proyecto.

**Tecnologías**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

**Convenciones y licencia**

[![Conventional Commits](https://img.shields.io/badge/Conventional_Commits-FE5196?style=flat-square&logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org/es/v1.0.0/)
[![Keep a Changelog](https://img.shields.io/badge/Keep_a_Changelog-0057B8?style=flat-square)](https://keepachangelog.com/es-ES/1.1.0/)
[![Versionado semántico](https://img.shields.io/badge/SemVer-3F4551?style=flat-square)](https://semver.org/lang/es/)
[![Licencia MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

[![Última versión](https://img.shields.io/github/v/release/daniabe98/grano-web-animada?style=flat-square&color=0057B8)](https://github.com/daniabe98/grano-web-animada/releases/latest)

**Acceso a la web**

[![Ver East Crema Grain en GitHub Pages](https://img.shields.io/badge/Ver_la_web-GitHub_Pages-0057B8?style=for-the-badge&logo=github)](https://daniabe98.github.io/grano-web-animada/)

![Portada de East Crema Grain en escritorio con la taza de café y el acceso a la selección internacional](capturas/ordenador.png)

[Vista móvil a 360 px](capturas/movil.png) · [Historial de commits en GitHub](capturas/commits.png)

## Características principales

- Diseño responsive adaptable a dispositivos móviles y ordenadores.
- Aparición escalonada de los elementos de la portada mediante <code>@keyframes</code>.
- Simulación del vapor de una taza de café mediante animaciones CSS.
- Tarjetas con giro 3D para consultar la procedencia y las características de cada café.
- Transiciones en botones y enlaces para proporcionar una respuesta visual al usuario.
- Etiquetas flotantes en los campos del formulario de reserva.
- Aparición progresiva de los elementos al hacer scroll.
- Navegación mediante teclado con indicadores de foco visibles.
- Adaptación a las preferencias de movimiento reducido del usuario.

> Todas las animaciones e interacciones de la página se han desarrollado exclusivamente con HTML5 y CSS3, sin utilizar JavaScript ni librerías externas.

## Tecnologías utilizadas

| Tecnología | Utilización |
| --- | --- |
| HTML5 | Estructura semántica y organización del contenido. |
| CSS3 | Diseño responsive, estilos, transiciones y animaciones. |
| Git | Control de versiones y seguimiento de los cambios realizados. |
| GitHub | Alojamiento del repositorio y gestión de versiones y releases. |
| GitHub Pages | Publicación y despliegue automático de la página web. |
| Visual Studio Code | Entorno de edición del código. |
| Lighthouse | Evaluación de la accesibilidad de la página web. |

## Estructura del proyecto

~~~text
grano-web-animada/
├── index.html              # Estructura de la página web
├── favicon.svg             # Icono de la pestaña del navegador
├── README.md               # Documentación del proyecto
├── CHANGELOG.md            # Registro de cambios y versiones
├── LICENSE                 # Licencia MIT
├── css/
│   ├── estilos.css         # Diseño, colores y estilos adaptables
│   └── animaciones.css     # Animaciones y transiciones
└── capturas/
    ├── ordenador.png       # Vista de escritorio (1280 px)
    ├── movil.png           # Vista móvil (360 px)
    ├── commits.png         # Historial de commits
    ├── lighthouse-movil.png       # Accesibilidad en móvil
    └── lighthouse-escritorio.png  # Accesibilidad en escritorio
~~~

He mantenido las dos hojas CSS del material de clase para facilitar el mantenimiento. Por ejemplo, puedo cambiar la paleta de colores en <code>estilos.css</code> y ajustar la duración del giro de las tarjetas en <code>animaciones.css</code>.

## Cómo ejecutar el proyecto en local

Necesitas Git para clonar el repositorio y un navegador actualizado para ver la web. Visual Studio Code y su extensión Live Server son opcionales.

1. Clona el repositorio y entra en la carpeta del proyecto.

   ~~~bash
   git clone https://github.com/daniabe98/grano-web-animada.git
   cd grano-web-animada
   ~~~

2. Abre <code>index.html</code> directamente en el navegador. Si prefieres usar Live Server, abre la carpeta en Visual Studio Code con el siguiente comando.

   ~~~bash
   code .
   ~~~

   En el explorador de Visual Studio Code, haz clic derecho sobre <code>index.html</code> y selecciona **Open with Live Server**.

La web funciona con HTML5 y CSS3. Puedes verla sin instalar dependencias adicionales ni configurar un servidor.

## Accesibilidad

Durante el desarrollo de la página se han tenido en cuenta diferentes aspectos de accesibilidad para facilitar la navegación y la interacción de los usuarios.

- Utilización de etiquetas HTML semánticas.
- Navegación mediante teclado utilizando el tabulador.
- Indicadores de foco visibles mediante <code>:focus-visible</code>.
- Acceso al contenido de las tarjetas mediante ratón, teclado y dispositivos táctiles.
- Adaptación a las preferencias de movimiento reducido mediante <code>prefers-reduced-motion</code>.
- Contraste adecuado entre los colores del texto y el fondo.

### Resultados de Lighthouse

El 20 de diciembre de 2026 se evaluó la accesibilidad de la [web publicada en GitHub Pages](https://daniabe98.github.io/grano-web-animada/) con Lighthouse 13.9.1. Los enlaces de la tabla abren las capturas de los informes.

| Categoría | Móvil | Escritorio |
| --- | --- | --- |
| Accesibilidad | [100/100](capturas/lighthouse-movil.png) | [100/100](capturas/lighthouse-escritorio.png) |

Ambos informes registraron 23 comprobaciones automáticas superadas. También se probó el giro de las tarjetas con el teclado, el ratón y el toque simulado.

## Convenciones y control de versiones

Durante esta práctica he utilizado tres convenciones habituales en el desarrollo profesional de software. Los mensajes de commit explican cada cambio, el registro de cambios resume las novedades de cada versión y las etiquetas permiten recuperar el código de cada etapa.

### Conventional Commits

Para identificar la finalidad de cada cambio en el [historial de GitHub](https://github.com/daniabe98/grano-web-animada/commits/main/), he seguido esta estructura de [Conventional Commits](https://www.conventionalcommits.org/es/v1.0.0/).

~~~text
tipo(ámbito): descripción

Cuerpo del commit (opcional)
~~~

- **Tipo.** Identifica la naturaleza del cambio.
- **Ámbito.** Indica la parte del proyecto afectada.
- **Descripción.** Resume el cambio. En esta práctica he utilizado el imperativo.
- **Cuerpo.** Permite ampliar la información cuando resulta necesario.

| Tipo | Finalidad |
| --- | --- |
| `feat` | Incorporación de funcionalidades. |
| `docs` | Creación o actualización de documentación. |

Estos son cuatro ejemplos reales del repositorio.

~~~text
feat(css): Añade tarjetas con giro 3D
feat(marca): Personaliza la identidad visual
docs(css): Añade comentarios al código
docs(accesibilidad): Añade capturas de Lighthouse
~~~

El ámbito `css` aparece tanto en el giro de las tarjetas como en sus comentarios. El tipo permite distinguir qué commit cambió el comportamiento y cuál lo documentó. Esta estructura también facilita la generación automática de notas de publicación.

### Keep a Changelog

El archivo [CHANGELOG.md](CHANGELOG.md) sigue las recomendaciones de [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/). Cada versión incluye su identificador, la fecha y un resumen de los cambios, con la versión más reciente al principio.

| Categoría | Finalidad |
| --- | --- |
| Added | Nuevas funcionalidades. |
| Changed | Modificaciones de funcionalidades existentes. |
| Deprecated | Funcionalidades cuyo uso se desaconseja. |
| Removed | Funcionalidades eliminadas. |
| Fixed | Corrección de errores. |
| Security | Correcciones relacionadas con la seguridad. |

He traducido al castellano las categorías utilizadas en el proyecto. El apartado `Unreleased` recoge los cambios pendientes de publicación en una nueva versión.

### Versionado semántico

El [versionado semántico](https://semver.org/lang/es/) utiliza tres números en el orden `MAJOR.MINOR.PATCH`. En esta web tomamos como referencia la compatibilidad de las rutas y los enlaces a secciones.

| Componente | Cuándo aumenta en una versión estable |
| --- | --- |
| `MAJOR` | Se introducen cambios incompatibles con versiones anteriores. |
| `MINOR` | Se añaden funcionalidades compatibles con versiones anteriores. |
| `PATCH` | Se corrigen errores manteniendo la compatibilidad. |

Durante el desarrollo inicial he utilizado versiones `0.x.x`. Una vez completada la personalización, asigné las etiquetas a los commits originales para poder consultar el código de cada checkpoint.

| Versión | Cambios realizados |
| --- | --- |
| [v0.1.0](https://github.com/daniabe98/grano-web-animada/tree/v0.1.0) | Estructura HTML inicial. |
| [v0.2.0](https://github.com/daniabe98/grano-web-animada/tree/v0.2.0) | Diseño adaptable y variables de movimiento. |
| [v0.3.0](https://github.com/daniabe98/grano-web-animada/tree/v0.3.0) | Transiciones, interacciones y etiquetas flotantes. |
| [v0.4.0](https://github.com/daniabe98/grano-web-animada/tree/v0.4.0) | Animaciones de portada y vapor de la taza. |
| [v0.5.0](https://github.com/daniabe98/grano-web-animada/tree/v0.5.0) | Tarjetas con giro tridimensional. |
| [v0.6.0](https://github.com/daniabe98/grano-web-animada/tree/v0.6.0) | Animaciones vinculadas al desplazamiento y movimiento reducido. |
| [v0.7.0](https://github.com/daniabe98/grano-web-animada/tree/v0.7.0) | Personalización de la identidad visual y comentarios CSS. |
| [v0.7.1](https://github.com/daniabe98/grano-web-animada/tree/v0.7.1) | Incorporación del favicon. |
| [v1.0.0](https://github.com/daniabe98/grano-web-animada/releases/tag/v1.0.0) | Primera entrega estable con documentación y capturas. |

Por ejemplo, al [comparar v0.4.0 con v0.5.0](https://github.com/daniabe98/grano-web-animada/compare/v0.4.0...v0.5.0) se pueden revisar las reglas CSS que introdujeron el giro de las tarjetas.

### Despliegue automático con GitHub Pages

GitHub Pages publica la web desde la raíz de la rama `main`, donde se encuentra `index.html`. Al subir los cambios a esa rama con `git push`, GitHub inicia el flujo **pages build and deployment**. Así se publicó cada checkpoint de la práctica.

1. **Preparación.** GitHub Actions obtiene los archivos del commit, genera el sitio con Jekyll y guarda el resultado en un paquete de publicación.
2. **Despliegue.** GitHub Pages publica ese paquete en la [dirección de East Crema Grain](https://daniabe98.github.io/grano-web-animada/).
3. **Comprobación.** Desde la [pestaña Actions](https://github.com/daniabe98/grano-web-animada/actions) puedo consultar el estado de cada ejecución, identificar el commit que la inició y revisar los registros si falla algún paso.

En un flujo de integración y despliegue continuos (CI/CD), la integración continua permite comprobar los cambios mediante pruebas automáticas y el despliegue continuo publica los cambios validados. En esta práctica, GitHub automatiza la preparación y la publicación. Las pruebas de interacción y las auditorías de Lighthouse se ejecutaron por separado.

[Consultar una ejecución completada del despliegue](https://github.com/daniabe98/grano-web-animada/actions/runs/50661290093)

## Qué he aprendido

### Control de versiones con Git y GitHub

Durante esta práctica he aprendido a utilizar una metodología de commits que considero que puedo trasladar a mi entorno laboral para mantener una organización más profesional del código. El uso de convenciones como Conventional Commits mejora la visibilidad y la trazabilidad de los cambios realizados, facilitando la comprensión del historial del proyecto.

### Versionado semántico

Considero que una de las principales ventajas del versionado semántico es que permite establecer una metodología común, comprensible y estandarizada para identificar las diferentes versiones de un proyecto. Esto facilita la identificación de cambios que puedan afectar a la compatibilidad y agiliza el trabajo entre los integrantes de un equipo de desarrollo.

### Animaciones CSS

La técnica de animación que más interesante me ha resultado ha sido la rotación de las tarjetas 180 grados, ya que nunca la había utilizado anteriormente.

En particular, me ha llamado la atención el funcionamiento de la propiedad <code>backface-visibility: hidden</code>, que permite ocultar el contenido de la cara posterior de un elemento cuando está de espaldas al usuario, consiguiendo un efecto tridimensional mediante CSS.

### Despliegue automático

Considero especialmente útil la posibilidad de consultar los despliegues mediante paneles visuales como los que proporciona GitHub Actions. Estos permiten comprender de manera sencilla el funcionamiento de los pipelines de integración y despliegue continuos (CI/CD), consultar el estado de cada ejecución e identificar posibles errores.

Además, la utilización de GitHub Pages facilita considerablemente el prototipado, ya que permite publicar una página web y visualizar los cambios realizados en un entorno accesible desde cualquier dispositivo.

## Uso de herramientas de inteligencia artificial

Durante el desarrollo de esta práctica he utilizado ChatGPT y Codex como herramientas de apoyo al aprendizaje, el desarrollo y la documentación del proyecto.

### Aprendizaje de animaciones CSS

He utilizado la inteligencia artificial para profundizar en el funcionamiento de las animaciones CSS proporcionadas en el material de la sesión, revisando individualmente cada bloque de código y resolviendo dudas sobre las propiedades utilizadas.

Este proceso me ha permitido comprender mejor conceptos como las curvas de aceleración `cubic-bezier`, las transformaciones tridimensionales, las animaciones mediante `@keyframes` y la utilización de preferencias de accesibilidad.

Para trabajar los comentarios del código he explicado con mis propias palabras el funcionamiento de las animaciones, utilizando la IA para contrastar mis explicaciones, corregir imprecisiones técnicas y obtener propuestas de redacción cuando lo he necesitado.

### Documentación del proyecto

He utilizado estas herramientas para estructurar y redactar la documentación del proyecto, revisar la ortografía y conocer las convenciones profesionales de documentación y control de versiones.

En particular, me han servido de apoyo para comprender y aplicar:

- **Conventional Commits**, para establecer una estructura común en los mensajes de commit.
- **Keep a Changelog**, para organizar y documentar los cambios entre versiones.
- **Semantic Versioning**, para identificar las diferentes etapas de desarrollo del proyecto.

La documentación se ha trabajado de manera progresiva, revisando los distintos apartados y aportando mis propias decisiones y reflexiones sobre el aprendizaje adquirido.

### Automatización de pruebas y accesibilidad

He utilizado Codex para automatizar la generación de capturas de pantalla en diferentes resoluciones, la comprobación de enlaces y la ejecución de auditorías de accesibilidad mediante Lighthouse.

Estas comprobaciones me han permitido verificar el funcionamiento de la página en diferentes dispositivos y comprobar el cumplimiento de los criterios de accesibilidad establecidos en la práctica.

### Valoración personal

Considero que la utilización de la inteligencia artificial como herramienta de apoyo al desarrollo resulta especialmente interesante por su capacidad para facilitar el aprendizaje de conceptos técnicos, agilizar la elaboración de documentación y automatizar tareas repetitivas.

Esta experiencia me ha permitido explorar un flujo de trabajo que considero aplicable a mi entorno profesional, manteniendo la revisión de los resultados y la toma de decisiones como parte fundamental del proceso.

## Autoría

**Daniel Abellán**<br>
Desarrollador backend y estudiante de Desarrollo de Aplicaciones Multiplataforma (DAM).

Proyecto realizado como parte del módulo de Diseño de Interfaces de segundo curso, a partir del material proporcionado durante la sesión de clase.

- [Perfil de GitHub](https://github.com/daniabe98)
- [Portfolio profesional](https://daniabe98.github.io/)
- [Repositorio del proyecto](https://github.com/daniabe98/grano-web-animada)

## Licencia

Este proyecto se distribuye bajo la licencia MIT, que permite utilizar, modificar y distribuir el código, siempre que se conserve el aviso de copyright y la licencia correspondiente.

Consulta el archivo [LICENSE](https://github.com/daniabe98/grano-web-animada/blob/main/LICENSE) para obtener más información.

© 2026 Daniel Abellán.

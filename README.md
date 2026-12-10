# PádelComunidad · Las Dunas

Proyecto de Diseño de Interfaces Web (0615), 2.º DAW.
Autor: David Marimón Sarmiento.

Interfaz de reservas de una pista de pádel para la comunidad
Las Dunas. Realizado mediante la Ruta B: VS Code, HTML y SCSS.

Es un prototipo estático: no guarda reservas ni procesa pagos reales.

## Puesta en marcha

Necesitas Node.js y npm. Comprueba su instalación con:

```bash
node -v
npm -v
```

Si faltan las dependencias del proyecto, ejecuta:

```bash
npm install
```

Para compilar los estilos y comprobar el SCSS:

```bash
npm run check
```

Abre index.html en el navegador o mediante Live Preview.
Para consultar los componentes y los tokens, abre guia.html.

| Comando | Función |
| --- | --- |
| `npm run dev` | Compila los estilos y vigila los cambios |
| `npm run build` | Compila una vez |
| `npm run lint` | Comprueba las reglas de Stylelint |
| `npm run check` | Ejecuta la compilación y Stylelint |

## Organización

| Ruta | Contenido |
| --- | --- |
| `scss/main.scss` | Entrada principal de Sass |
| `scss/_capas.scss` | Orden de las capas de la cascada |
| `scss/abstracts/` | Tokens Sass, funciones y mixins |
| `scss/tokens/` | Generación de variables CSS y temas |
| `scss/base/` | Estilos generales de las etiquetas HTML |
| `scss/layout/` | Navegación, contenedores y distribuciones adaptables |
| `scss/components/` | Botones, turnos y otros componentes |
| `scss/utilities/` | Clases de utilidad |
| `css/estilos.css` | CSS generado; no se modifica manualmente |
| `docs/` | Decisiones, comprobaciones y evidencias |

## Fase 3: diseño adaptable

El diseño utiliza un enfoque Mobile-First. Las adaptaciones se
añaden mediante el mixin desde(), con los puntos de ruptura
md (48em), lg (64em) y xl (90em).

- Menú inferior fijo en móvil y navegación en la cabecera desde md.
- Formulario de reserva y resumen en dos columnas desde lg.
- Rejilla de turnos que se adapta al espacio disponible.
- Índice lateral en las páginas de lectura desde lg.
- Tabla de Mis turnos con desplazamiento horizontal propio.
- Tipografía fluida mediante los tokens de la plantilla.

Las justificaciones se encuentran en [Decisiones de diseño](docs/decisiones.md).

## Comprobaciones

La plantilla incluye funciones Sass que verifican los pares
de contraste configurados para los temas claro y oscuro.

Stylelint comprueba las reglas del proyecto, incluida la prohibición
de max-width en las media queries para mantener el enfoque Mobile-First.

Antes de guardar los cambios en un commit se ejecuta:

```bash
npm run check
```

## Fase 3: mediciones de main

Mediciones realizadas en Chrome DevTools, con la página al inicio,
calculando el área de main que intersecta con el viewport mediante
getBoundingClientRect(). Todas están entre el 50 % y el 85 %.

| Página | Viewport | Área de main | Evidencia |
| --- | --- | --- | --- |
| Turnos | 390 × 844 | 81,3 % | [Captura](docs/medidas/index-390.png) |
| Turnos | 768 × 1024 | 63,7 % | [Captura](docs/medidas/index-768.png) |
| Turnos | 1440 × 900 | 59,0 % | [Captura](docs/medidas/index-1440.png) |
| Confirmar reserva | 390 × 844 | 81,3 % | [Captura](docs/medidas/reserva-390.png) |
| Confirmar reserva | 768 × 1024 | 79,5 % | [Captura](docs/medidas/reserva-768.png) |
| Confirmar reserva | 1440 × 900 | 68,7 % | [Captura](docs/medidas/reserva-1440.png) |

En móvil, este cálculo geométrico incluye la franja de main situada
detrás del menú fijo inferior.
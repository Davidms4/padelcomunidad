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
| `scss/themes/` | Hoja alternativa de impresión |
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

## Mediciones de main

Mediciones realizadas en Chrome DevTools, con la página al inicio,
calculando el área de main que intersecta con el viewport mediante
getBoundingClientRect(). Las filas de 390 × 844 se actualizaron en S09
con el selector de tema en Sistema y Chrome en modo claro. Las demás
conservan las mediciones de Fase 3. Todas están entre el 50 % y el 85 %.

| Página | Viewport | Área de main | Evidencia |
| --- | --- | --- | --- |
| Turnos | 390 × 844 | 71,7 % | [Captura S09](docs/medidas/index-390-s09.png) |
| Turnos | 768 × 1024 | 63,7 % | [Captura](docs/medidas/index-768.png) |
| Turnos | 1440 × 900 | 59,0 % | [Captura](docs/medidas/index-1440.png) |
| Confirmar reserva | 390 × 844 | 71,7 % | [Captura S09](docs/medidas/reserva-390-s09.png) |
| Confirmar reserva | 768 × 1024 | 79,5 % | [Captura](docs/medidas/reserva-768.png) |
| Confirmar reserva | 1440 × 900 | 68,7 % | [Captura](docs/medidas/reserva-1440.png) |

En móvil, este cálculo geométrico incluye la franja de main situada
detrás del menú fijo inferior.

## Fase 4: impresión del justificante

Chrome con medio `print` y tema Oscuro seleccionado mostró el justificante
en negro sobre blanco, con la dirección `normas.html` junto al enlace.
El menú, el selector de tema y las acciones de pantalla quedan ocultos.

- [Emulación de impresión a 390 px](docs/impresion/justificante-390.png)
- [Emulación de impresión a 1440 px](docs/impresion/justificante-1440.png)
- [Justificante impreso en una página A4](docs/justificante.pdf)

## Conflictos de cascada

El conflicto 1, sobre la rejilla de la reserva en Fase 3, está descrito
en [Decisiones de diseño](docs/decisiones.md#cascada-y-especificidad).

### Conflicto 2 · Aviso de pago de invitados

| Selector | Desglose | Especificidad |
| --- | --- | --- |
| `.reserva__formulario:has([name="invitados"][value="0"]:checked) .aviso` | `.reserva__formulario` y `.aviso` aportan `(0,1,0)` cada una. `:has()` suma su argumento, con `(0,1,0)` por cada atributo y por `:checked`. | `(0,5,0)` |
| `.reserva__formulario:has(:where([name="invitados"][value="0"]:checked)) .aviso` | Cada clase aporta `(0,1,0)`. El argumento de `:has()` suma cero porque está dentro de `:where()`. | `(0,2,0)` |

Stylelint rechazó el primer selector porque supera el máximo `(0,2,0)`.
En Chrome comprobé los dos cambios temporales.

- **Capa.** Al mover la regla de ocultación con `:where()` a `layout`,
  el aviso siguió visible con Ninguno. Ganó `.aviso { display: block; }`
  de `components` con `(0,1,0)` porque esa capa va después de `layout`.
  Al devolver la regla de ocultación a `components`, ganó su `(0,2,0)`.
- **Orden.** Al colocar el bucle antes de `.reserva__formulario .aviso__total`,
  con 2 invitados se vio el aviso y el importe quedó oculto. El selector
  `.reserva__formulario:has(:where([name="invitados"][value="2"]:checked)) .aviso__total--2`
  y la regla general tienen `(0,2,0)` y están en `components`. Ganó
  `display: none` por aparecer después. Restauré el bucle al final y
  volví a comprobar que se muestra el importe.

### Conflicto 3 · Impresión con el tema Oscuro

| Selector | Especificidad | Capa | Declaración |
| --- | --- | --- | --- |
| `:where(:root:has([name="tema"][value="oscuro"]:checked))` | `(0,0,0)` | `tokens` | `color-scheme: dark` |
| `:root` dentro de `@media print` | `(0,1,0)` | `impresion` | `color-scheme: light` |

Al imprimir, gana `impresion` porque su capa está después de `tokens`.
También sustituye los tokens de color por los del papel. Chrome mantuvo
Oscuro seleccionado mientras imprimía en negro sobre blanco.

## Estilos en línea

En las páginas del portal se usa `style="--ocupacion: 75%"` para pasar a
la barra el porcentaje de cada reserva. El SCSS decide cómo dibujarla
y obtiene sus colores de los tokens. Escribir `width` y `background`
en cada fila mezclaría ese dato con la presentación y duplicaría estilos
que deben ser comunes. La guía usa el mismo mecanismo para sus muestras.

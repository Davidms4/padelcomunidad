# Documento de decisiones de diseño

## Ruta de trabajo

- [ ] Ruta A · Figma
- [X] Ruta B · VS Code

He elegido trabajar en VS Code porque puedo cambiar los estilos y ver
el resultado directamente en el navegador. Así no tengo que actualizar
también el diseño en Figma.

## 1. Color (RA1 · CE b)

He usado el tono 322° que corresponde al caso de Las Dunas.
La escala mantiene ese tono y un croma de 0.04, cambiando la luminosidad
para obtener morados claros y oscuros.

En el tema claro uso el acento-700 y en el oscuro el acento-400,
para que destaquen sobre el fondo. No he mantenido el turquesa
porque no era el color asignado a mi caso.

El contraste del acento sobre la superficie es de 7,24:1 en claro
y 6,71:1 en oscuro. Los dos superan el mínimo de 4,5:1.

De momento no he añadido tokens ni pares de contraste nuevos.
He ejecutado npm run check y no ha dado errores.

## 2. Tipografía (RA1 · CE b)

He mantenido system-ui porque se lee bien y no necesita descargar
fuentes externas. He descartado una fuente decorativa porque la web
se centra en consultar horarios y hacer reservas.

El tamaño base es de 16 px en móvil y 18 px en escritorio.
La escala aumenta con una razón de 1.2 en móvil y 1.25 en escritorio.
Así se diferencian los títulos del texto sin que en móvil sean
demasiado grandes.

He limitado los párrafos a 65ch para que las líneas no sean demasiado
largas en pantallas grandes. He descartado que ocupen todo el ancho
porque cuesta más seguir la lectura.

## 3. Espaciado y forma

He mantenido los espacios de la plantilla, basados en múltiplos de
4 px, para que la separación entre elementos sea consistente.

Los campos usan un radio de 8 px y las tarjetas de 12 px.
He descartado poner medidas distintas en cada elemento porque
sería más difícil mantener el mismo estilo en toda la web.

## 4. Componentes (RA1 · CE f)

| Componente | Estados | Cómo se resuelve en CSS |
| --- | --- | --- |
| Botón | Normal, hover, foco, desactivado y secundario | Usa tokens, `:hover`, `:focus-visible`, `:disabled` y la clase `.boton--secundario`. |
| Turno | Disponible, seleccionado, ocupado y foco | Uso Grid para colocar el radio y los textos. Con `:has()` cambia la tarjeta según el estado del radio. El ocupado lleva borde discontinuo y el texto «Ocupado». |
| Contador de invitados | Opción marcada y foco | Cuatro radios del 0 al 3, colocados en fila con Flexbox. Uso `:has(:checked)` para la selección y `:has(:focus-visible)` para el foco. |
| Aviso de pago | Normal | Borde de acento, fondo tenue y concepto con fuente monoespaciada. Incluye importe, teléfono y concepto. |

He mantenido los radios visibles para reconocer la opción seleccionada
sin depender solo del color. He descartado usar botones con JavaScript
porque los radios ya permiten elegir una única opción y usar el teclado.

El aviso muestra un ejemplo fijo de 2 invitados a 2 € cada uno.
En esta fase solo se pide diseñar el componente.

## 5. Comparativa de tecnologías (RA1 · CE e · RA2 · CE i)

| Criterio | Figma | Penpot | Diseño en código |
| --- | --- | --- | --- |
| Coste / licencia | Herramienta propietaria, con plan gratuito limitado y planes de pago. | Código abierto, con posibilidad de alojarlo en un servidor propio. | HTML y CSS no requieren pagar licencias; puedo trabajar con VS Code. |
| Traslado a código | Permite consultar el diseño para implementarlo después. | Permite inspeccionar medidas y obtener referencias de CSS y HTML. | El diseño ya está implementado y se prueba en el navegador. |
| Mantenimiento | Hay que mantener el diseño y su implementación coordinados. | También requiere coordinar el archivo de diseño con el código. | Los componentes y la guía usan los mismos tokens. |

| Criterio | Sass + CSS propio | CSS nativo sin preprocesador | Bootstrap / Tailwind |
| --- | --- | --- | --- |
| Tokens y temas | Mapas y funciones Sass generan las variables CSS de los temas. | Puede usar variables CSS y temas sin compilar Sass. | Ofrecen sus propios sistemas de personalización. |
| Peso del CSS final | Depende de las reglas que escriba y genere al compilar. | Depende de las reglas que escriba. | Bootstrap completo incluye estilos que quizá no use; Tailwind genera estilos según las clases detectadas. |
| Control de la cascada | Organizo los estilos con módulos, BEM y `@layer`. | También permite BEM y `@layer`, pero sin los módulos de Sass. | Hay que adaptarse a las clases y organización del framework. |

**Decisión y motivo:**

He elegido VS Code y Sass con CSS propio porque puedo ver el resultado
directamente en el navegador y aprovechar los mapas, funciones y mixins
de la plantilla. La plantilla incluye funciones Sass que comprueban los contrastes al compilar..

He descartado Figma y Penpot para no mantener otro diseño aparte.
CSS nativo permitiría hacer la interfaz, pero no aprovecharía las
herramientas Sass de la plantilla. No uso Bootstrap ni Tailwind porque
la práctica pide trabajar sin frameworks y crear nuestros componentes.

## Decisiones por dispositivo

### Enfoque Mobile-First

El diseño parte de una columna para pantallas pequeñas. Las
adaptaciones se añaden con el mixin desde() y los puntos de ruptura
md (48em), lg (64em) y xl (90em).

Se utilizan em para que los puntos de ruptura tengan en cuenta
el tamaño de fuente inicial del navegador. Stylelint prohíbe
max-width en las media queries para mantener el enfoque Mobile-First.

### Navegación

En móvil, el menú permanece fijo abajo para facilitar el acceso
a las tres secciones principales. Los enlaces tienen una altura
mínima de 44px y la página reserva espacio inferior para el menú.

Desde md, el mismo menú se coloca en la cabecera. No se duplica
el HTML: el orden de tabulación sigue el DOM, aunque en móvil
el foco se desplaza visualmente desde la cabecera al menú inferior.
Se conserva el foco visible y el enlace para saltar al contenido.

### Confirmar reserva

En móvil y tablet se utiliza una columna, con el resumen antes
del formulario para revisar los datos primero.

Desde lg, el formulario ocupa la columna izquierda y el resumen
la derecha, con una proporción de 2fr y 1fr. El resumen utiliza
position: sticky para mantenerse visible durante el desplazamiento,
dentro de los límites de su contenedor. El orden del DOM se conserva.

### Rejilla de turnos

Las tarjetas utilizan auto-fill y minmax para distribuirse según
el espacio disponible, sin necesitar puntos de ruptura específicos.

El mínimo min(100%, 14rem) permite que cada tarjeta se ajuste
al contenedor cuando la pantalla es estrecha. El uso de rem
también permite que la rejilla se reorganice al aumentar el texto.

### Páginas de lectura

En móvil, el índice aparece antes del contenido. Desde lg,
se sitúa en una columna lateral de 14rem y permanece visible
con sticky. Desde xl, esa columna aumenta a 18rem.

### Control de desbordamientos

La tabla de Mis turnos está dentro de una región con desplazamiento
horizontal, nombre accesible y acceso mediante teclado.

Los correos largos pueden partirse con overflow-wrap: anywhere.
No se ocultan los desbordamientos de toda la página mediante
overflow-x: hidden.

### Alternativa descartada

Se descartó mantener el menú siempre en la parte superior en móvil.
Esa opción mantiene próximos los elementos en el recorrido visual
del foco, pero el menú deja de estar visible al bajar por la página.

Se eligió el menú inferior fijo para mantener accesibles las
secciones principales, asumiendo que ocupa parte del viewport.

### Mediciones

Las seis mediciones de Turnos y Confirmar reserva están documentadas
en el README, con capturas en docs/medidas. En S09, las dos páginas
ocupan el 71,7 % del viewport de 390 × 844 con el selector de tema.

### Cascada y especificidad

Los estilos de la reserva están dentro de la capa layout y utilizan
clases BEM para identificar sus elementos.

Por ejemplo, .reserva define una columna como diseño inicial.
Desde lg, otra regla con el mismo selector cambia la distribución
a dos columnas. Ambas tienen la misma especificidad y pertenecen
a la misma capa: cuando se cumple la media query, prevalece
la declaración que aparece después.

Así adapto la distribución sin utilizar selectores más complejos
ni recurrir a !important.

### Tipografía fluida

He mantenido la escala tipográfica fluida de la plantilla.
Sass calcula un tamaño mínimo y máximo para cada paso y utiliza
la función fluido() para generar los tokens --paso-0, --paso-1
y los demás tamaños.

Esto permite adaptar el texto al ancho de pantalla manteniendo
una escala coherente entre el cuerpo y los títulos. Los componentes
reutilizan esos tokens en lugar de definir tamaños independientes.

He descartado utilizar un único tamaño fijo para todas las pantallas,
porque la escala fluida aprovecha mejor el espacio disponible.

## Fase 4 · Hojas alternativas

El tema cambia el valor que `light-dark()` toma para los tokens de
color. Los componentes conservan sus reglas y leen el mismo token
en los dos temas.

El selector parte de Sistema en cada página para respetar la preferencia del
dispositivo. La elección manual de Claro u Oscuro afecta a la página abierta.
Al navegar hay que repetirla, lo que reduce la flexibilidad y eficiencia de
uso, una de las heurísticas de Nielsen.

En papel se mantienen los datos de la reserva y el contacto de la
comunidad. Se ocultan el menú, el selector, el salto y los botones,
que son controles de pantalla. Se quitan los fondos de cabecera y pie
para ahorrar tinta y se añade la dirección a los enlaces de contenido.

## Fase 4 · Asistencia de IA

Codex (OpenAI) asistió en la lectura del enunciado, los cambios de HTML y
Sass, la redacción de la documentación y las comprobaciones en Chrome,
incluidas las mediciones y la impresión del justificante. El trabajo sigue
la plantilla de la profesora, la Fase 3 y la ficha de Las Dunas. David
Marimon revisa cada bloque antes de autorizar su commit y publicación.

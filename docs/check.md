# Documento de preguntas cortas sobre mi proyecto de diseño

## A1. Color y tipografia

1. En el paso 0 podemos ver como el tamaño minimo en rem seria el primer parametro que recibe clamp que es 1 rem y el maximo es el ultimo que rebibe que es de 1.125 rem. Que este dentro de clamp es neceasrio ya que clamp restringe el numero al rango entre min y max.

```
Aclaración docente: 1rem=16px
```

2. Esa esta linea de codigo podemos ver como se utiliza la variable var es utilizada como valor en cualquier propiedad de un elemento. Esto funcion porejemplo nos ayuda a guardar el color determinado en una variable que por ejemplo nos ayuda a que cuando cambiemos el color todos los que tengan ese color selecionado cambie sin tener que ir uno a uno.

```
Aclaración docente: var no es no es una variable es una función.
```

## A2. Tecnologias de diseño

Podriamos utilizar como herramienta de diseño si estuvieramos en una empresa Figma la cual es una aplicacion donde no necesitariamos visual studio code, donde probablemente sea un poco mas intuitivo porque las herramientas estan mas visibles y por eso en algunas empresas se usa mas, a mi parecer pese a tener esa ventaja me parece que puede ser algo mas lento porque no puedes ver directamente los resultados en el navegador y tienes que ir actualizando el diseño en figma.

## A3. Preprocesadores

1. --color-acento: light-dark(#635166, #bea9c0); este token aparece en estos archivos: estilos.css, _tokens.scss, _invitados.scss y _turno.scss. Lo que hace que se compile ese color para pasarlo al navegador es es del scss con el npm run check se compila y pasa en formato css al navegador el cual lo interpreta y lo muestra.
```
Aclaración docente: te ha faltado indicar los ficheros HTML por los que pasa.
```

2. La plantilla usa  @use que lo que hace es mediante main.scss que es la hoja maestra del proyecto compila a css/estilos.css mediante npm run dev para que se pase a css y el navegador lo interprete.
El @forward es lo que usamos por ejemplo en index.scss para llamra a otros archivos scss. esto lo que hace este módulo no genera CSS: lo que hace es exponer variables, funciones y mixins. Cada parcial lo carga con:  @use "../abstracts" as *.
El @import permite importar reglas desde otras hojas de estilo. Estas reglas deben preceder a todos los otros tipos de reglas, excepto a las reglas @charset; como esto no es una declaración anidada, no puede ser usado dentro de grupos condicionales de reglas-at.
```
Aclaración docente: la plantilla no usa @import porque está obsoleto y no se aconseja su uso.
```

3. Falso se debe de compilar para que al navegador le llege el css y poder mostrarlo. Para eso usamos npm run check

## A4. Navegacion de la pagina nueva

1. Si tenemos incidencias.html lo que haria probablemente es ponerlo en el footer y asi se podria acceder de todas las demas
```
Aclaración docente: ¿Cúantos puntos te quitaban en un examen de bachillerato por no poner ni un solo acento?
```

2. Si lo que se refiere la pregunta es como volver a incidencias es atraves del footer pero si se refiere una vez dentro del footer como volveriamos a index seria dandole al logo padel las dunas el cual te lleva a index.
```
Aclaración docente: a través
```

3. nuestro origen seria index el destino incidencias mediante el footer

4. yo creo que no deberia de ir en el menu principal ya que si es para consultar incidencias no es tan necesario como reservar pista que es para lo que es.
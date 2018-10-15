¡Bienvenidos a la wiki de Svelto.ECS!
Por favor, siéntete libre de modificar esta wiki si puedes agregarle más valor.

Svelto.ECS es el resultado de años de investigación y aplicación de los principios SOLID en el desarrollo de juegos. Es una de las muchas implementaciones del paradigma ECS disponible para c # con algunas características únicas y novedosas, introducidas para resolver los problemas intrínsecos que se derivan del patron en sí.

A simple vista

La forma más sencilla de verificar las características fundamentales de Svelto.ECS es descargar el ejemplo de vainilla. (en ingles)

https://github.com/sebas77/Svelto.ECS.Examples.Vanilla/blob/master/Svelto.ECS.Example/src/Svelto-ECS-Simplest-Example-Ever/Example/SimpleContext.cs

Desafortunadamente, no hay una manera simple de entender la teoría detrás de este código que podría parecer simple, pero confusa al mismo tiempo. Por lo tanto, la única forma de proceder es dedicar un tiempo a leer los artículos y probar los ejemplos proporcionados.

Introducción

Últimamente he estado discutiendo Svelto.ECS ampliamente con varios programadores, más o menos experimentados. Recolecté muchos comentarios y tomé muchas notas que utilizaré como punto de partida para mis próximos artículos, donde hablaré más sobre la teoría y las buenas prácticas. Solo para dar un poco de spoiler, me di cuenta de que el mayor obstáculo al que se enfrentan los nuevos codificadores al comenzar a usar Svelto.ECS es el cambio de paradigma de programación . Es asombroso cuánto tengo que escribir para explicar los nuevos conceptos introducidos por Svelto.ECS en comparación con la pequeña cantidad de código escrito para desarrollar el entorno. De hecho, si bien el entorno en sí es muy simple (y liviano), aprender cómo pasar de la programación orientada a objetos, basada en herencia de clase o incluso al simple diseño basado en componentes de Unity, al diseño "nuevo" modular y desacoplado que Svelto.ECS te fuerza a usar, es lo que generalmente desalienta a las personas a adoptar el entorno.

Al ser el entorno ampliamente utilizado en Freejam , también noté que es gracias a mi disponibilidad continua para explicar los conceptos fundamentales que mis colegas tienen menos dificultades para adaptarse al flujo de trabajo. Aunque Svelto.ECS trata de ser lo más rígido posible, los malos hábitos son difíciles de morir, por lo que los usuarios tienden a abusar de la poca flexibilidad que queda para adaptar el entorno a los paradigmas "antiguos" con los que se sienten cómodos. Esto puede causar una catástrofe debido a malentendidos o reinterpretación de los conceptos que están detrás de la lógica del entorno. Es por eso que el autor comprometioo a escribir tantos artículos como le es posible, especialmente porque sabe que el paradigma ECS es la mejor solución que encontro hasta ahora para escribir código eficiente y mantenible para grandes proyectos que se reformulan y reforman varias veces a lo largo de los años. y Robocraft , así como Cardlife, son la prueba existente de lo que se trata de demostrar.

No voy a hablar mucho sobre las teorías detrás del entorno en este artículo, pero quiero recalcar lo que llevó a abandonar el uso de un contenedor IoC y comenzar a utilizar exclusivamente el entorno ECS: un contenedor IoC es muy Herramienta peligrosa si se usa sin Inversión de Control en mente. ¡Bienvenido al wiki de Svelto.ECS!
Por favor, siéntase libre de modificar este wiki si puede agregar más valor.

Svelto.ECS es el resultado de años de investigación y aplicación de los principios SOLID en el desarrollo de juegos. Es una de las muchas implementaciones del paradigma ECS disponible para c # con algunas características únicas novedosas, introducidas para resolver los problemas intrínsecos derivados del uso del patrón en sí.

Este wiki no es de ninguna manera un sustituto de los muchos artículos escritos en el blog http://www.sebaslab.com/ , pero los complementa. Cualquiera que tenga un buen entendimiento de svelto es libre de contribuir a ello. Este Wiki realmente necesita tu ayuda.
A simple vista

La forma más sencilla de verificar las características fundamentales de Svelto.ECS es descargar el ejemplo de vainilla .

https://github.com/sebas77/Svelto.ECS.Examples.Vanilla/blob/master/Svelto.ECS.Example/src/Svelto-ECS-Simplest-Example-Ever/Example/SimpleContext.cs

Desafortunadamente, no hay una manera breve de entender la teoría detrás de este código que podría parecer simple, pero confusa al mismo tiempo. Por lo tanto, la única forma de proceder es dedicar un tiempo a leer mis artículos y probar los ejemplos proporcionados.
Introducción

No voy a hablar mucho sobre las teorías detrás del marco en este artículo, pero quiero recordar lo que me llevó a abandonar el uso de un contenedor IoC y comenzar a utilizar exclusivamente el marco ECS: un contenedor IoC es muy Herramienta peligrosa si se usa sin Inversión de Control en mente. Se debe distinguir entre inversión de control de creación y inversión de control de flujo . La inversión de control de flujo es básicamente el principio de Hollywood "No nos llames, nosotros te llamaremos" . Esto significa que las dependencias inyectadas deberian de usarse directamente a través de métodos públicos, al hacerlo, solo estarias usando un contenedor IoC como sustituto de cualquier otra forma de inyección global como singletons. Sin embargo, una vez que se utiliza un contenedor de IoC siguiendo el principio de IoC, principalmente se termina usando el patrón de plantilla repetidamente para inyectar administradores que solo se utilizan para registrar las entidades a administrar. En un contexto real de inversión de control de flujo, los administradores siempre están a cargo de manejar las entidades. ¿Suena como de lo que trata el patrón ECS? De hecho asi es. A partir de este razonamiento, se tomo el patrón ECS y se desarrollo en un marco rígido hasta el punto en que se puede considerar el usarlo, como adoptar un nuevo paradigma de codificación.

## [[Raiz de composicion (composition root) | Raiz de composicion (composition root)]]
## [[Conceptos Basicos | Conceptos Basicos]]
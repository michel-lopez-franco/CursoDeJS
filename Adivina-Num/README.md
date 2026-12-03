# Adivina el Número

## Vista previa

### Versión actual

![Vista de escritorio](assets/index.png)

![Vista en celular](assets/index-movil.png)

### Primera versión

Así se veía antes de rediseñarlo con CSS:

![Escritorio](assets/index-escritorio.png)
![Móvil](assets/index-movil.jpeg)
![Primera versión](assets/index-prueba.png)
Juego en el que hay que adivinar un número secreto entre 1 y 100.

## Cómo se juega

1. La página elige al azar un número del 1 al 100.
2. Escribe tu número y envíalo.
3. Un mensaje te dice si te quedaste corto o te pasaste.
4. Tienes **10 intentos**. Si se acaban sin acertar, pierdes la partida.
5. Con el botón de reinicio puedes empezar otra partida.

La página muestra los intentos restantes y los números que ya probaste.

## Cómo ejecutar

Abre `index.html` en el navegador, o usa la extensión **Live Server** de VS Code.

## Estructura

```
Adivina-Num/
├── index.html    # Estructura de la página
├── styles.css    # Estilos
└── script.js     # Lógica del juego
```

## Conceptos practicados

- Números aleatorios con `Math.random()`.
- Eventos de formulario (`submit`).
- Condicionales para dar pistas.
- Arreglos para guardar el historial de intentos.
- Actualización del contenido de la página desde JavaScript.

## Tecnologías

HTML5, CSS3 y JavaScript.

## Ver en línea

- Adivina el número: https://luistunas7874-droid.github.io/CursoDeJS/Adivina-Num/index.html


# Archipiélago procedural

Escena 3D interactiva en el navegador: islas, mar, barcos, pueblos, un faro, una bandada de aves y tormentas, todo generado por código en tiempo real. No usa modelos, texturas ni archivos de sonido; todo está en un solo archivo, `index.html`, con [three.js](https://threejs.org/) r128 cargado desde cdnjs.

Hecho por Claude Opus 5.5 (esfuerzo alto).

## Cómo abrirlo

Abre `index.html` en un navegador moderno con conexión a internet (para cargar three.js). No hace falta instalar nada.

## Controles

- **Hora del día**: mueve el sol, o deja que el tiempo avance solo.
- **Clima**: despejado, nublado o tormenta (lluvia, rayos, viento y mar más bravo).
- **Oleaje** y **aves** (hasta 1 000).
- **Cámara**: cinemática, libre o siguiendo a las aves. Arrastra para girar, rueda o pellizco para acercar y doble clic para centrar la vista en un punto.
- **Sonido**: mar, viento, lluvia y truenos sintetizados.
- **Ocultar interfaz** (tecla H) para capturas limpias.
- **Generar islas nuevas**: un archipiélago distinto con cada semilla.

## Qué hay dentro

| Parte | Técnica |
| --- | --- |
| Terreno | Ruido fractal con deformación de dominio sobre 66 000 vértices, color por altura y pendiente |
| Agua | Shader propio con cuatro olas de Gerstner, reflejo de Fresnel y espuma según la profundidad real |
| Barcos | Las mismas olas calculadas también en JavaScript para que floten, cabeceen y se escoren |
| Cielo | Sol, luna, estrellas y atardecer en la GPU; luz y niebla que siguen la hora y el clima |
| Aves | Algoritmo boids (separación, alineación, cohesión) sobre una rejilla espacial |
| Pueblos y bosques | Instancias con sombras; ventanas que se encienden de noche |
| Sonido | Web Audio con ruido filtrado, sin archivos |
| Rendimiento | Resolución que se ajusta sola según los FPS |

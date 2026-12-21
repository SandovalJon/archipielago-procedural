# Archipiélago procedural

**Demo en vivo: https://sandovaljon.github.io/archipielago-procedural/**

Escena 3D interactiva en el navegador: islas, mar, barcos con estela, un velero que puedes pilotar, pueblos con humo, un faro, una bandada de aves perseguida por un halcón, luciérnagas, aurora, arcoíris y tormentas, todo generado por código en tiempo real. No usa modelos, texturas ni archivos de sonido; todo está en un solo archivo, `index.html`, con [three.js](https://threejs.org/) r128 cargado desde cdnjs.

**Versión actual: 9.0** · Hecho por Claude Opus 5.5 (esfuerzo alto).

## Cómo abrirlo

Abre `index.html` en un navegador moderno con conexión a internet (para cargar three.js). No hace falta instalar nada.

## Controles

- **Hora del día**: mueve el sol, o deja que el tiempo avance solo.
- **Clima**: despejado, nublado o tormenta (lluvia, rayos, viento y mar más bravo). Al despejar con el sol bajo sale el arcoíris.
- **Oleaje** y **aves** (hasta 1 000).
- **Cámara**:
  - *Cinemática*: vuelo automático.
  - *Libre*: arrastra para girar, rueda o pellizco para acercar, doble clic para centrar la vista en un punto.
  - *Seguir aves*: va detrás de la bandada.
  - *Navegar*: pilota el velero de vela naranja con ← → / A D (timón) y ↑ ↓ / W S (velocidad), o con los botones en pantalla. Si lo sueltas, sigue en piloto automático.
- **Sonido**: mar, viento, lluvia, truenos, gaviotas y grillos sintetizados.
- **Foto**: captura la escena para guardarla.
- **Ocultar** (tecla H) para capturas limpias.
- **Pantalla completa**, si el navegador lo permite.
- **Estación**: primavera, verano, otoño o invierno.
- **Clima**: despejado, nublado, tormenta o niebla (con la sirena del faro).
- **Tesoros**: paseando a pie, busca los 8 cofres escondidos en cada isla; brillan cuando te acercas.
- **Diario del explorador**: 12 logros (ver la ballena, una estrella fugaz, nadar, subir a una cumbre…) que se guardan en el navegador.
- **Nadar**: al pasear a pie, entra en el mar y nadarás.
- **Saltar**: al pasear a pie, tecla Espacio (o el botón Saltar en el móvil).
- **Fuegos artificiales**: espectáculo sobre la bahía del faro (tecla G); la cámara cinemática los sigue.
- **Las estaciones pasan solas**: cada amanecer llega la estación siguiente.
- **Música**: música ambiental que se compone sola según la hora del día.
- **Regata**: en *Navegar*, pulsa *Empezar regata* (o R) y pasa por las cinco boyas antes de volver a la salida.
- **Minimapa**: haz clic en un punto para llevar allí la cámara (paseando a pie, te lleva allí si es tierra).
- **Pasear a pie**: W S o ↑ ↓ para andar y A D o ← → para girar. Haz clic en la escena para mirar con el ratón sin arrastrar (Esc lo suelta); si no lo mueves, la vista mira al frente sola.
- **Atajos**: 1–5 cámaras, C clima, E estación, N islas nuevas, R regata, M sonido, P foto, F pantalla completa, H ocultar.
- **En el móvil**: un dedo para girar, pellizco para acercar y doble toque para centrar; en *Navegar*, botones grandes para el timón.
- **Semilla**: cada archipiélago tiene un número. Escribe uno y pulsa *Ir*, genera islas nuevas o copia el enlace para compartir esa isla exacta (`#semilla-123456`).

## Qué hay dentro

| Parte | Técnica |
| --- | --- |
| Terreno | Ruido fractal con deformación de dominio sobre 66 000 vértices, color por altura y pendiente |
| Agua | Shader propio con cuatro olas de Gerstner, reflejo de Fresnel y espuma según la profundidad real |
| Barcos | Las mismas olas calculadas en JavaScript para que floten, cabeceen y se escoren; estelas en cinta y piloto automático que esquiva la costa |
| Cielo | Sol, luna, estrellas, aurora y arcoíris en la GPU; luz y niebla que siguen la hora y el clima |
| Aves | Boids (separación, alineación, cohesión) sobre una rejilla espacial, con un halcón depredador del que huyen |
| Vida | Pueblos con ventanas que se encienden y humo de chimeneas, luciérnagas, miles de árboles y nubes con sombras |
| Sonido | Web Audio con ruido filtrado y osciladores, sin archivos |
| Rendimiento | Resolución que se ajusta sola según los FPS |

## Versiones

| Versión | Novedades |
| --- | --- |
| 9.0 | Diario del explorador con 12 logros que se guardan, nadar en el mar al pasear a pie, cangrejos que corren de lado por la arena y hojas de otoño o pétalos de primavera que caen girando. |
| 8.0 | Molinos de viento que giran con el viento, hogueras en la playa donde los vecinos se reúnen de noche, mariposas en primavera y verano, campanas que dan la hora y saltos al pasear a pie. |
| 7.0 | Vecinos que pasean por los pueblos, rebaños de ovejas, fuegos artificiales con destellos y estruendo, brújula hacia el tesoro más cercano y estaciones que pasan solas en cada amanecer. |
| 6.0 | Búsqueda de tesoros a pie (8 cofres por isla, guardados al encontrarlos), clima con niebla y sirena del faro, música ambiental generativa, pasos al andar y fotos con aspecto de postal. |
| 5.0.1 | Paseo a pie sin arrastrar: clic en la escena para mirar con el ratón (Esc lo suelta) y la vista se endereza sola mirando al frente. |
| 5.0 | Modo *Pasear a pie* en primera persona por las islas, barco fantasma que repite tu mejor regata, una ballena que sale a respirar con su chorro, globo aerostático y estrellas fugaces. |
| 4.0.1 | Corregido el timón: A/D, las flechas y los botones Babor/Estribor giraban al revés. |
| 4.0 | Estaciones del año (en invierno nieva y la nieve cubre las islas; en otoño los árboles se vuelven rojos y naranjas), regata entre seis boyas con cronómetro y récord por isla, minimapa clicable, delfines que acompañan al velero, rayos visibles con ramas y atajos de teclado. |
| 3.2 | Adaptada al móvil: panel como hoja inferior que se cierra sola, timón con botones grandes, doble toque para centrar, pantalla completa, márgenes para la muesca y menos carga gráfica en teléfonos. La cámara del barco ya no se mete en la costa. |
| 3.1 | Número de versión visible en la página y enlace a las novedades. |
| 3.0 | Velero pilotable, estelas de los barcos, halcón que caza a la bandada, luciérnagas, humo de chimeneas, aurora, arcoíris, gaviotas y grillos, fotos y semillas para compartir por enlace. |
| 2.0 | Clima con nubes y tormentas (lluvia, rayos, viento), barcos que flotan sobre las olas, pueblos con ventanas encendidas, sonido sintetizado, hasta 1 000 aves, doble clic para centrar la vista y resolución automática. |
| 1.0 | Primera versión: terreno procedural, agua con olas de Gerstner, cielo con día y noche, faro, bandada de aves y bosques. |

# Cazaduendes AR

**Haz la pistola con la mano y caza duendes en tu propia sala.** Es un juego de realidad aumentada que corre en el navegador del celular, sin instalar nada.

**Jugar:** https://jharemrojas-netizen.github.io/cazaduendes-ar/

<!-- Cuando tengas el GIF de 15 s, guárdalo como demo.gif y quita estas marcas:
![Demo de Cazaduendes AR](demo.gif)
-->

## Cómo se juega

1. Abre el enlace en Chrome (Android) o Safari (iPhone) y toca **Jugar**.
2. Acepta los permisos de cámara y, en iPhone, también el de movimiento.
3. Pon la mano delante de la cámara, a 30-50 cm. Estira índice y medio, y dobla los otros dedos.
4. Mantén la mira sobre el duende unos 0,3 s: dispara solo.

Si no ves al duende, gira el celular hacia donde indica la flecha.

| Control | Acción |
|---|---|
| Gesto de pistola | Apunta y dispara |
| Toque o clic | Dispara siempre, también sin cámara |
| Usar cámara frontal / trasera | Cambia de cámara |
| Debug | Muestra FPS, tiempo de detección y estado de la cámara |
| Mantener `G` (PC) | El mouse actúa como la mano |

## Probarlo en tu PC

Necesitas Python e internet. Desde esta carpeta:

```
python -m http.server 8080 --bind 127.0.0.1
```

Abre `http://localhost:8080`. En el celular hace falta HTTPS, porque sin él el navegador bloquea la cámara. GitHub Pages ya lo incluye.

## Opciones del enlace

| Parámetro | Efecto |
|---|---|
| `?debug=1` | Abre el panel Debug desde el inicio |
| `?gpu=1` | Detecta la mano con la GPU en lugar de la CPU |
| `?lado=320` | Analiza una imagen más pequeña |
| `?hilo=0` | Detecta la mano sin hilo aparte |

## Cómo funciona

Todo está en un solo archivo, `index.html`:

- **Three.js** dibuja al duende sobre el video de la cámara.
- **MediaPipe Hand Landmarker** ubica 21 puntos de la mano. Los ángulos de los dedos indican si es una pistola.
- **Un hilo aparte (Web Worker)** hace la detección para que el juego no se detenga mientras analiza cada imagen.
- **El giroscopio** mantiene a los duendes en su dirección cuando giras el celular.
- **Web Audio** genera los sonidos con código, sin archivos.

### Rendimiento en un Motorola G20

| Versión | FPS | Detección |
|---|---|---|
| Primera, sin hilo aparte | 7 | 125 ms |
| Hilo aparte con GPU | 25 | 188 ms |
| Hilo aparte con CPU (por defecto) | 52-54 | unos 260 ms |

La CPU tarda más por detección, pero deja la GPU libre para dibujar el juego.

## Límites conocidos

- Los duendes flotan en una dirección. No se anclan a muebles ni al piso, y no se quedan en su sitio si caminas.
- La mira va algo detrás de los movimientos rápidos en celulares modestos.
- La detección falla más con poca luz.
- La primera carga descarga más de 20 MB; conviene usar wifi.
- Con la cámara frontal no se usa el giroscopio.

## Privacidad

El video se analiza en tu propio dispositivo. El código de este juego no lo graba ni lo envía.

Las librerías y el modelo de mano se descargan de jsDelivr y Google. Además, MediaPipe envía a Google estadísticas de rendimiento y uso de la librería, según su [aviso de privacidad](https://www.npmjs.com/package/@mediapipe/tasks-vision) y la [política de Google](https://policies.google.com/privacy).

## Créditos

- [Three.js](https://threejs.org/) (licencia MIT)
- [MediaPipe](https://ai.google.dev/edge/mediapipe/solutions/vision/hand_landmarker), de Google (licencia Apache 2.0)
- Hecho con ayuda de Claude

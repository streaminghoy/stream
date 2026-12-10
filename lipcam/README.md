# LipCam Director

Hace auto-switch de cámaras en un podcast a partir del **movimiento de la boca**, sin analizar audio. Es un solo HTML y corre 100 % local en Chrome: MediaPipe FaceLandmarker en WASM, con GPU o CPU.

## Cómo decide

1. **Por persona**: lee 10 features de boca (jawOpen, labio inferior y superior, funnel, pucker, close, stretch, roll, apertura geométrica y ancho de comisuras). Calcula la *actividad articulatoria* como la suma de |Δfeature| por segundo, suavizada con EMA. Al resultado le resta un **piso de ruido adaptativo** por persona, que solo se adapta mientras esa persona no habla.
   - Una boca abierta quieta (bostezo, mueca) **no** dispara: hace falta modulación.
2. **Histéresis**: tiene umbral ON y OFF, ataque (200 ms) y *release* (800 ms), para no soltar en las pausas entre palabras.
3. **Risa**: se activa con sonrisa ≥ umbral y mandíbula abierta, sostenidas durante `laughMs`.
4. **Director**, en orden de prioridad:

   | Situación | Plano |
   |---|---|
   | Plano de "variedad" en curso | GENERAL |
   | Alguien se ríe | GENERAL |
   | Hablan 2 o más durante más de `overlapMs` (se pisan) | GENERAL |
   | Habla uno solo | Su primer plano |
   | Silencio durante más de `silenceMs` (opcional) | GENERAL |
   | Primer plano de más de `maxCloseMs` (opcional) | GENERAL por `varietyWideMs` |

   El candidato tiene que sostenerse `confirmMs` y el plano al aire tiene que llevar al menos `minShotMs` antes de cortar. Un corte manual congela el AUTO durante `manualHoldMs`.

## Salidas

| Tipo | Qué envía | "Destino" de cada plano |
|---|---|---|
| OBS | websocket v5 `SetCurrentProgramScene`, o en Studio mode PVW + `TriggerStudioModeTransition` | Nombre de escena |
| vMix | `GET :8088/api/?Function=Cut|Fade|…&Input=X&Duration=` | Número, nombre o key del input |
| Companion | `POST /api/location/<p>/<r>/<c>/press` | `página/fila/columna` |
| HTTP genérico | GET/POST con plantilla `{target} {shot} {name} {reason}` | Lo que necesite el receptor (sMix, etc.) |

vMix, Companion y HTTP salen como `no-cors` ("fire & forget"). Si el host no responde, se marca en rojo.

## Puesta en marcha

1. Serví la carpeta en localhost, porque la cámara y el SHA-256 de OBS necesitan contexto seguro:
   ```
   cd stream && python -m http.server 8080
   ```
   Después abrí `http://localhost:8080/lipcam/` en Chrome.
2. **Fuente de análisis**: lo ideal es **un plano general con las 2 caras**, con la Persona 1 en la mitad izquierda y la Persona 2 en la derecha. Si la cámara ya la tiene tomada OBS o vMix, usá:
   - OBS → *Virtual Camera* (con una escena del plano general)
   - vMix → *External Output* / *Virtual Camera*
   - NDI Tools → *NDI Webcam Input* con una salida NDI del general

   También podés usar 2 fuentes (una por persona) con la región en "Cuadro completo".
3. Para calibrar, cada invitado habla y después se queda callado. La barra tiene que cruzar la marca roja (ON) cuando habla y quedar debajo de la amarilla (OFF) cuando está callado. Se ajusta con **Sensibilidad** por persona o con los umbrales globales.
4. Configurá la salida y los destinos, probala con **"Probar salida"** y ensayá con las teclas Q, W, E, R, Z y X sin cámaras.
5. Activá **AUTO** con la tecla `A`. Siempre arranca apagado.

### Para que no se frene en segundo plano

El loop corre en un Worker, pero Chrome igual puede frenar una ventana tapada o minimizada. Lanzá una instancia dedicada así:
```
chrome.exe --user-data-dir=C:\lipcam --disable-background-timer-throttling --disable-renderer-backgrounding --disable-backgrounding-occluded-windows --app=http://localhost:8080/lipcam/
```

### Offline (sin internet en el control)

```
npm pack @mediapipe/tasks-vision@0.10.14 && tar xzf mediapipe-tasks-vision-0.10.14.tgz
mv package lipcam/mediapipe
curl -o lipcam/mediapipe/face_landmarker.task https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task
```
En *Motor / Config*, cargá `Base = /lipcam/mediapipe` y `Modelo = /lipcam/mediapipe/face_landmarker.task`.

## Limitaciones

- Con perfiles de más de unos 45°, manos en la cara o un micrófono tapando la boca, los landmarks se degradan. Posicioná los micrófonos de forma que no tapen la boca desde la cámara de análisis.
- Mascar chicle o asentir con muecas puede dar falsos positivos. Se mitiga con el ataque y la sensibilidad.

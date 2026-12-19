# realtime-castsports-ai
Narración deportiva en vivo con IA. El programa mira un video (un enlace o tu pantalla), le pide a Gemini
una frase de locutor cada pocos segundos y la lee en voz alta. Solo produce **audio**: el marcador y las
imágenes los pones tú (por ejemplo en OBS).

## Características

- **Deportes:** fútbol, fútbol sala, voleibol, baloncesto, atletismo, natación, danza artística, gimnasia,
  tenis, béisbol, rugby, ciclismo y genérico. Puedes crear los tuyos desde la interfaz.
- **Fuentes de video:** cualquier enlace web (YouTube, VDO.Ninja, Twitch…) o captura de pantalla.
- **Voces:** Edge TTS (gratis), Gemini TTS y ElevenLabs, con respaldo automático a Edge TTS si algo falla.
- **Contexto:** participantes, dorsales, historia del encuentro y patrocinadores que se mencionan en los silencios.
- **Perfiles:** guarda y carga el contexto de cada evento en archivos JSON.
- Las locuciones de audio se borran apenas se usan.

## Instalación

Requiere Python 3.10 o superior (Windows, macOS o Linux).

```
pip install -r requirements.txt
playwright install chromium
python relator_ia.py
```

## Uso rápido

1. En **Claves**, pega tu clave de Gemini (gratis en https://aistudio.google.com/apikey).
2. En **Partido**, elige el deporte y escribe participantes, colores y contexto.
3. En **Fuente**, pega el enlace del video (o elige "Pantalla").
4. En **Voz**, elige el motor.
5. Pulsa **Iniciar**. Para transmitir, captura el audio del sistema con OBS (o un cable de audio virtual).

## Añadir un deporte

Pestaña **Deportes** → Nuevo → escribe el nombre, el estilo de voz y qué debe narrar la IA → Guardar.
También puedes editar `deportes.json` a mano: cada deporte tiene `estilo` y `foco`.

## Claves y privacidad

- Las claves **no se guardan** en ningún archivo. Se pegan en la app o se leen de `GEMINI_API_KEY` y `ELEVENLABS_API_KEY`.
- Las capturas del video se envían a la API de Gemini. En los planes gratuitos, Google puede usar los datos
  enviados para mejorar sus productos. **Si hay menores en el video, obtén antes la autorización de la
  institución y de los padres, y revisa los términos vigentes del servicio.**
- Respeta los derechos de transmisión: no retransmitas imágenes de partidos con derechos de TV.

## Límites conocidos

- La IA ve fotos sueltas, no movimiento: narra bien el ritmo y la posición, pero se pierde jugadas rápidas.
- Siempre hay unos segundos de retraso entre la jugada y la voz.
- Los nombres de modelos de Gemini y ElevenLabs cambian seguido: si ves un error 404, edita el modelo en la app.
- Los planes gratuitos tienen cuotas; con capturas muy seguidas se agotan pronto.

## Solución de problemas

- **Siempre dice SILENCIO:** revisa `ultima_captura.jpg` para ver lo que ve la IA (pantalla negra, botón de play, aviso de cookies). Marca "Ver el navegador" para resolverlo a mano.
- **Error 404:** el nombre del modelo no existe en tu cuenta; cámbialo.
- **YouTube no deja incrustar:** usa el enlace normal o la fuente "Pantalla".

## Licencia

MIT. No está afiliado a Google ni a ElevenLabs.

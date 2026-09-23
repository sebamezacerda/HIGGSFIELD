# Kit de prueba — Tesseract vs. el montaje a mano

Tesseract (Mirage, 22/09/2026) es un motor local de edicion y motion graphics
expuesto a agentes como skills. **No genera video**: edita el material que se le
da. O sea que no compite con Higgsfield —que es lo que genera los planos, la voz
y la musica— sino con la parte del pipeline que hoy esta hecha a mano con ffmpeg
y Python.

La pregunta que la prueba tiene que contestar no es "se ve lindo", es
**cuanto cuesta cambiar algo**. Ese es el costo que hoy duele.

## Instalacion

    npx skills add mirage-hq/Tesseract

Instala dos skills (`tesseract-video` y `tesseract-motion`) que Claude Code toma
solas. El CLI se baja aparte, la primera vez que el agente lo necesita.

Requisitos verificados en el contenedor de esta sesion: Linux x86_64 con glibc
2.35+, unzip, Python 3, loader de Vulkan **y un driver** —en un contenedor sin
GPU hace falta `mesa-vulkan-drivers` para tener lavapipe por software—, ALSA,
libstdc++ y zlib. En un Mac con GPU nada de esto aplica.

El bundle de la v0.2.0 son 91 MB e incluye el binario, las libs de ffmpeg 7.1.5
y los fuentes de ffmpeg y de las dependencias de cargo. El SHA256 publicado
calza con el del archivo.

## Insumos

| Qué | Link |
|---|---|
| SQM, corte final 3:15 | https://d2ol7oe51mr4n9.cloudfront.net/user_3GZDp50cX9i6ZJdtP9xYJIH5Moh/64c3fac9-b6d9-4717-9ba5-90b01c104255.mp4 |
| Velaria General, corte final 3:09 | https://d2ol7oe51mr4n9.cloudfront.net/user_3GZDp50cX9i6ZJdtP9xYJIH5Moh/027af0a9-32b6-4366-8de5-ca0bef74ad7d.mp4 |
| Grilla de 8 s «cinco personas» | https://d2ol7oe51mr4n9.cloudfront.net/user_3GZDp50cX9i6ZJdtP9xYJIH5Moh/5e947a80-206e-42af-bbd2-11c9ad042341.mp4 |

Los cinco planos sueltos que arman la grilla (Veo 3.1 Lite, 4 s, 1344x768):

    .../hf_20260905_025236_3fe353f0-ae36-42cc-b3ab-3bf518e3fd2e.mp4   planificacion
    .../hf_20260905_025236_bb55f09f-19c2-4283-815c-7e96123d425f.mp4   logistica
    .../hf_20260905_025236_5cbabf11-532e-4ee9-a4e1-8ac426abdcbb.mp4   comercial
    .../hf_20260905_025246_8540a8f0-b84c-4152-8493-9ce74044fa26.mp4   planta
    .../hf_20260905_025236_29a835b7-b809-4b5d-b752-24146274afa9.mp4   finanzas

(base: `https://d8j0ntlcm91z4.cloudfront.net/user_3GZDp50cX9i6ZJdtP9xYJIH5Moh/`)

## Marca

    --ink      #0B0F17     fondo
    --ink2     #151C2B
    --accent   #2456D6     azul de marca
    --accent-hi #7DA0F2    azul claro, para tipografia sobre fondo oscuro
    --light    #F5F7FA
    --text     #111827
    --mute2    #55606F     gris legible sobre fondo claro
    --steel    #8A94A6     solo sobre fondo oscuro
    --warn     #D9A03C

Tipografias: IBM Plex Sans (400/500/600) e IBM Plex Mono (400/500).

## Prueba 1 — el cambio puntual (la que importa)

Sobre la grilla de 8 s ya renderizada, pedir **tres cambios a la vez**:

1. correr el remate de abajo 400 ms antes,
2. cambiar la etiqueta `PLANTA · CAPACIDAD` por `PRODUCCION · PLANTA`,
3. bajar los cinco paneles a 60 % de velocidad.

Con el montaje a mano eso es regenerar un `filter_complex` de 25 nodos y volver
a renderizar los 8 s enteros. Con Tesseract deberia ser una edicion puntual
sobre un proyecto que persiste.

**Lo que se mide:** cuantos pasos, cuanto tarda, y si el resto del plano queda
identico o se movio algo que nadie pidio.

## Prueba 2 — el corte 9:16 con subtitulos

Del corte final de SQM, sacar **30 segundos verticales para redes**, con los
subtitulos quemados y la banda de marca. Es trabajo que hoy no existe y que
igual habria que hacer.

**Lo que se mide:** si los subtitulos salen del audio real y caen bien, y si el
reencuadre respeta la tipografia en vez de cortarla.

## Especificacion de la grilla, por si se rehace desde cero

Cuadro 1920x1080 a 25 fps sobre `--ink`. Grilla de 3x3 celdas de 640x360 —que
son 16:9 exactas, sin recortes—. Se encienden cinco en quincunce:

    (0,0)  ---   (2,0)
     ---  (1,1)   ---
    (0,2)  ---   (2,2)

Cada panel va con 8 px de aire adentro de su celda. Entradas escalonadas en
0,2 / 0,9 / 1,6 / 2,3 / 3,0 s con fundido de 0,6 s. Los clips corren a media
velocidad para cubrir los 8 s. La etiqueta de cada panel entra medio segundo
despues que su panel, en Mono 15 px `--accent-hi`, abajo a la izquierda, con un
tic de acento de 3x16 px. La celda (1,0) lleva `LUNES` en Mono 17 px `--steel`
y `07:00` en Sans 84 px `--light`, desde el segundo 0. La celda (1,2) lleva el
remate a los 5,3 s: «La decision llega» / «el jueves.» en Sans 38 px, la segunda
linea en `--accent-hi`, y debajo `UNO A TRES DIAS DESPUES` en Mono 14 px
`--steel`.

Referencia medida de la version a mano — luminancia media por celda a los 7 s:

    104,0   21,1   93,6
     15,0  101,5   15,0
     85,8   19,3   48,1

Las dos celdas con tipografia quedan en 19-21 y las dos vacias en 15,0 exacto.
La celda (2,2) en 48,1 esta notoriamente mas oscura que el resto: es el plano
del analista en penumbra, y conviene subirlo.

## Lo que NO conviene probar

Los dos cortes finales no son un problema de edicion: son 27 laminas
tipograficas renderizadas pixel-exactas desde HTML con Playwright, manejadas por
datos. Ese pipeline es bueno en lo suyo. Donde Tesseract puede ganar es en todo
lo que pasa **despues** del render: montaje, retiming, graficos sobre material
filmado, sonido y versiones.

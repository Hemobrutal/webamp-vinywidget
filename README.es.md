# Webamp para VinyDesk

[English](README.md) · **Español**

![Webamp funcionando como widget de VinyDesk, con su skin por defecto](preview.png)

[Webamp](https://github.com/captbaritone/webamp) como widget para [VinyDesk](https://github.com/Hemobrutal): un reproductor de música clásico en tu escritorio. Reproduce la música de una carpeta que eliges y abre las skins `.wsz` que le des.

Este repositorio también es un ejemplo. Si quieres aprender cómo se hace un widget de la comunidad para VinyDesk, o cómo se importa, aquí todo es pequeño y abierto: un `manifest.json`, un `index.html` y los archivos que carga.

> **Adaptación no oficial.** Webamp lo hacen [Jordan Eldredge](https://github.com/captbaritone) y los [colaboradores de Webamp](https://github.com/captbaritone/webamp/graphs/contributors). Este repositorio solo añade lo necesario para convertirlo en un widget de VinyDesk. No lo hace, respalda ni mantiene el proyecto Webamp. Si algo falla en este widget, avísanos aquí, no a Webamp.

## Qué lleva

| Archivo | Qué es |
| :--- | :--- |
| `manifest.json` | Dice qué es el widget y qué pide. |
| `index.html` | La página del widget: arranca Webamp y le da tu música y tus skins. |
| `webamp/webamp.butterchurn-bundle.min.mjs` | Webamp 2.3.1 con Milkdrop, tal como viene en el paquete de npm [`webamp@2.3.1`](https://www.npmjs.com/package/webamp/v/2.3.1) (`built/webamp.butterchurn-bundle.min.mjs`). Sin tocar. |
| `webamp/LICENSE.txt` | La licencia de Webamp (MIT). |
| `licenses/` | Las licencias de butterchurn y butterchurn-presets, la parte de Milkdrop (MIT). |
| `preview.png` | La imagen que VinyDesk enseña en su Catálogo. |
| `LICENSE.txt`, `NOTICE.txt` | Licencias: mira [Licencias](#licencias). |
| `tools/pack.py` | Crea el `.vinywidget` a partir de esta carpeta. |

Incluye **Milkdrop**, el visualizador de música, con [butterchurn](https://github.com/jberg/butterchurn) y sus presets. Empieza cerrado, porque usa el procesador mientras dibuja: ábrelo desde el menú de Webamp (el botoncito de arriba a la izquierda del reproductor) → **Milkdrop**. Se abre a la derecha del reproductor.

La única skin incluida es la que trae Webamp por defecto.

## Instalarlo en VinyDesk

### Desde el archivo de la Release

1. Descarga `webamp.vinywidget` de la [última Release](https://github.com/Hemobrutal/webamp-vinywidget/releases/latest).
2. Abre el Studio de VinyDesk y ve a **Catálogo**.
3. Pulsa **Añadir widget** → **Elegir archivo** y elige el archivo que descargaste. También puedes arrastrar el archivo al Studio.
4. El Studio enseña cuánto ocupa y lo que pide (mira [Permisos](#permisos)). Pulsa **Instalar**.
5. Elige la carpeta de tu música. Aparece en tu escritorio.

### Desde un enlace

1. Abre el Studio de VinyDesk y ve a **Catálogo**.
2. Pulsa **Añadir widget** y pega este enlace:

   ```
   https://github.com/Hemobrutal/webamp-vinywidget
   ```

3. Pulsa **Instalar** (o Intro). El Studio descarga la última Release y te pregunta como arriba.

Un widget instalado desde el enlace se actualiza solo cuando sale una Release nueva, salvo que apagues **Actualizarse solo** en sus opciones o la versión nueva pida un permiso más.

## Añadir skins

Webamp abre las skins clásicas `.wsz`. Hay miles en el [Winamp Skin Museum](https://skins.webamp.org/) (comprueba que puedes usar cada una).

1. En el Studio, abre las opciones del widget (el botón ☰ de su tarjeta) y pulsa **Abrir carpeta de datos**.
2. Pon tus archivos `.wsz` en la carpeta `skins` de ahí. El widget crea esa carpeta la primera vez que se abre.
3. En el Studio, en la tarjeta del widget, abre ☰ y pulsa **Recargar**: el widget se abre de nuevo y vuelve a leer sus carpetas, sin perder su sitio ni sus ajustes. Tus skins salen en **Skins**, en el menú de Webamp: el botoncito de arriba a la izquierda del reproductor. (El clic derecho abre el menú de VinyDesk, no el de Webamp.)

La skin que elijas es con la que se abre la próxima vez. Una skin que abras con **Load Skin…** también se copia a la carpeta `skins`, así que sigue en la lista.

Las skins se guardan en la carpeta de datos del widget: una actualización del widget nunca las borra.

## Permisos

Al instalarlo, VinyDesk te dice lo que pide. Puedes decir que no a cada cosa.

| Permiso | Para qué |
| :--- | :--- |
| **Leer una carpeta de música** (`files.folder`) | Para reproducir tus canciones. Solo ve la carpeta que elijas y las carpetas que tenga dentro. Puedes cambiarla luego con **Elegir carpeta** en el menú del widget. |
| **Seguir sonando en segundo plano** (`background`) | Para que la música no se pare cuando un juego o una ventana maximizada tapa el escritorio. Solo sigue abierto mientras suena. |

No pide Internet: no lee nada de la red ni envía nada a ningún sitio. Puedes arrastrar las ventanas de Webamp: el widget las sigue, y su página crece hacia la derecha y hacia abajo cuando sacas una ventana de ella.

## Crearlo tú

El `.vinywidget` es un ZIP sin comprimir con `manifest.json` primero y los archivos que carga la página. Para crearlo desde esta carpeta:

```
python tools/pack.py
```

Escribe `dist/webamp.vinywidget`. También puedes crearlo con VinyDesk: **Crear**, elige esta carpeta y luego **Crear .vinywidget**.

Para saber más sobre cómo hacer widgets, mira la guía para creadores dentro del Studio de VinyDesk (**Crear**).

## Licencias

- **Webamp** (`webamp/`): licencia MIT, Copyright (c) 2015 Jordan Eldredge. Mira [`webamp/LICENSE.txt`](webamp/LICENSE.txt). El archivo de Webamp también contiene bibliotecas de código abierto con las que se construye Webamp, cada una con su propia licencia.
- **Milkdrop**: [butterchurn](https://github.com/jberg/butterchurn) y [butterchurn-presets](https://github.com/jberg/butterchurn-presets), licencia MIT, Copyright (c) 2013-2018 Jordan Berg. Mira [`licenses/`](licenses). Los presets los hicieron muchas personas de la comunidad de Milkdrop; si hiciste alguno y quieres otro crédito o que se quite, [abre una issue](https://github.com/Hemobrutal/webamp-vinywidget/issues).
- **Esta adaptación** (`index.html`, `manifest.json`, `tools/`, los README): licencia MIT, Copyright (c) 2026 Hemobrutal. Mira [`LICENSE.txt`](LICENSE.txt).
- [`NOTICE.txt`](NOTICE.txt) recoge todo esto y viaja dentro del `.vinywidget`.

Winamp es una marca de su propietario. Este proyecto no tiene relación con ella.

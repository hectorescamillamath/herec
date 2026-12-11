<p align="center"><img src="imagenes/logo.png" width="160" alt="Logo de HE Rec"></p>

<h1 align="center">HE Rec — Manual de uso</h1>

<p align="center">Grabador de pantalla, cámara y voz para clases · Windows · versión 0.1</p>

---

<p align="center"><a href="https://github.com/hectorescamillamath/herec/raw/main/descargas/HE-Rec-0.1.zip"><b>⬇ Descargar HE Rec 0.1 para Windows (.zip)</b></a></p>

<p align="center">Gratis · Windows 10 u 11 · requiere Python 3.10 o superior · ver <a href="#1-instalación">instalación</a></p>

---

HE Rec graba **la pantalla completa, una zona o solo la cámara**, con tu voz y, si quieres, el sonido del computador. Mientras grabas puedes **dibujar encima de la pantalla**, mostrar tu **cámara en una burbuja** y **resaltar el puntero**. El resultado es un **MP4** listo para YouTube, Moodle o para editarlo en **HE Video**. Es una alternativa libre a programas como Camtasia, Loom u OBS.

![Interfaz de HE Rec](imagenes/interfaz.png)

## Contenido

1. [Instalación](#1-instalación)
2. [Grabar en 4 pasos](#2-grabar-en-4-pasos)
3. [Qué grabar: pantalla, zona o cámara](#3-qué-grabar-pantalla-zona-o-cámara)
4. [Sonido: micrófono y sonido del PC](#4-sonido-micrófono-y-sonido-del-pc)
5. [La burbuja de cámara](#5-la-burbuja-de-cámara)
6. [Durante la grabación: barra, pausa y dibujo](#6-durante-la-grabación-barra-pausa-y-dibujo)
7. [Mis grabaciones](#7-mis-grabaciones)
8. [Atajos de teclado](#8-atajos-de-teclado)
9. [Solución de problemas](#9-solución-de-problemas)
10. [Historial de versiones](#10-historial-de-versiones)

---

## 1. Instalación

Estos pasos sirven para cualquier persona que quiera instalar HE Rec en su propio computador.

**Requisitos**
- Windows 10 u 11.
- **Python 3.10 o superior**: descárgalo de <https://www.python.org/downloads/> y, en el instalador, marca la casilla **«Add python.exe to PATH»**.
- **FFmpeg** (lo instala `instalar.bat` automáticamente; también sirve si ya existe en `C:\ffmpeg`).
- Conexión a internet durante la instalación.

**Pasos**
1. **Descarga** el archivo [HE-Rec-0.1.zip](https://github.com/hectorescamillamath/herec/raw/main/descargas/HE-Rec-0.1.zip).
2. **Desbloquéalo** antes de descomprimirlo: clic derecho sobre el archivo → *Propiedades* → marca **«Desbloquear»** → *Aceptar*.
3. **Descomprímelo** en una carpeta fija, por ejemplo `C:\Programas` (no lo dejes dentro del .zip). Queda la carpeta **`HERec`**.
4. Entra en esa carpeta y haz doble clic en **`instalar.bat`**. Instala lo que necesita el programa, revisa FFmpeg y crea el acceso directo **HE Rec** en el escritorio y en el menú Inicio. Si Windows muestra «Windows protegió su PC», pulsa *Más información* → *Ejecutar de todas formas*.
5. Abre el programa desde el ícono del escritorio.

**Actualizar a una versión nueva:** descarga el .zip nuevo, descomprímelo **encima** de la carpeta anterior reemplazando los archivos y vuelve a ejecutar `instalar.bat`. Tus datos no se pierden.

> Si borras el acceso directo, vuelve a crearlo con `crear_acceso_directo.bat`. Si el programa no abre, ejecuta `iniciar.bat` para ver el mensaje de error.


## 2. Grabar en 4 pasos

1. En **¿Qué quieres grabar?** elige *Pantalla completa*, *Una zona* o *Solo la cámara*.
2. En **Sonido** elige tu micrófono. Pulsa **🎙 Probar micrófono** para escucharte 4 segundos.
3. Marca las ayudas que quieras: burbuja de cámara, halo del puntero, cuenta regresiva.
4. Pulsa **● Grabar** (o **F9**). Tras la cuenta regresiva empieza la grabación. Para terminar pulsa **⏹ Detener** en la barra flotante (o **F9** otra vez). El video aparece en **Mis grabaciones**.

Por defecto los videos se guardan en `Videos\HE Rec`, con el nombre `Grabación AAAA-MM-DD HH-MM-SS.mp4`. Puedes cambiar la carpeta en **Guardar en**.

## 3. Qué grabar: pantalla, zona o cámara

| Modo | Para qué sirve |
|---|---|
| 🖥 **Pantalla completa** | Clases con diapositivas, GeoGebra, Manim, el navegador. Si tienes dos monitores, elige cuál en **Monitor**. |
| ⬚ **Una zona** | Solo una parte de la pantalla (por ejemplo, una ventana). Pulsa **Marcar la zona…** y arrastra un rectángulo; *Esc* cancela. Mientras grabas, un borde rojo punteado muestra la zona (el borde no sale en el video). |
| 📷 **Solo la cámara** | Un video tuyo hablando, sin pantalla. |

**Fluidez:** 15 cuadros/s basta para diapositivas y pesa menos; 30 cuadros/s es mejor si hay movimiento.
**Calidad:** *Media* es la recomendada. Si el computador se pone lento al grabar, marca **Modo ligero**.

## 4. Sonido: micrófono y sonido del PC

- **Micrófono:** tu voz. Elige *— Ninguno —* para grabar sin voz.
- **Sonido del PC:** para que también se grabe lo que suena en el computador (un video, GeoGebra con sonido…), elige **Mezcla estéreo** (*Stereo Mix*). Las dos fuentes se mezclan en el video.

> **¿No aparece «Mezcla estéreo»?** En Windows: *Configuración → Sistema → Sonido → Más opciones de sonido → pestaña Grabar*. Clic derecho en un espacio vacío → **Mostrar dispositivos deshabilitados** → clic derecho en *Mezcla estéreo* → **Habilitar**. Luego pulsa **⟳ Actualizar dispositivos** en HE Rec. Algunos computadores no traen esta opción.

## 5. La burbuja de cámara

Marca **Mostrar mi cámara en una burbuja** para que aparezcas en una esquina mientras explicas. La burbuja es parte de la pantalla, así que **sale en el video tal como la ves**.

- **Muévela** arrastrándola; **cambia su tamaño** con la rueda del ratón.
- Elige el tamaño inicial (pequeña, mediana, grande), la forma (**círculo** o **rectángulo**) y el **efecto espejo**.
- Con **👁 Ver la burbuja ahora** la ves antes de grabar, para acomodarla.

![Barra de control, dibujos, burbuja, cuenta regresiva y halo](imagenes/herramientas.png)

## 6. Durante la grabación: barra, pausa y dibujo

Al grabar aparece una **barra flotante** en la parte superior. **Esta barra no sale en el video** (requiere Windows 10 versión 2004 o más reciente). La cuenta regresiva tampoco sale en el video.

| Botón | Qué hace |
|---|---|
| ⠿ | Arrastra la barra a otro lugar. |
| ● 00:00 | Tiempo grabado (amarillo cuando está en pausa). |
| ⏸ / ▶ | **Pausar / continuar** (F10). Lo que pasa durante la pausa no se graba. |
| ⏹ Detener | Termina y **guarda** el video (F9). |
| ✏ | **Dibujar sobre la pantalla** (F8). Mientras está activo, el ratón dibuja; vuelve a pulsarlo para usar la pantalla normalmente (los dibujos se quedan). |
| 🖊 🖍 ➜ ▭ ◯ | Lápiz, resaltador, flecha, rectángulo, elipse. |
| Colores | Rojo, amarillo, verde, azul, blanco, negro. |
| 🧽 | Borra todos los dibujos. El **clic derecho** sobre la pantalla deshace el último trazo. |
| 🗑 | **Descarta** la grabación sin guardar nada. |

El **halo amarillo** sigue al puntero y se agranda al hacer clic, para que tus estudiantes vean dónde señalas.

## 7. Mis grabaciones

A la derecha están tus videos, del más reciente al más antiguo, con una miniatura. Doble clic para verlo. Botones y clic derecho:

- **🎬 Editar en HE Video:** abre el video en HE Video para cortarlo, ponerle títulos o música.
- **📝 Transcribir:** lo abre en **HE Transcribe** para sacar el texto o los subtítulos.
- **🔁 Convertir en HE Convertir** (clic derecho): para comprimirlo o cambiar el formato.
- **✎ Renombrar**, **📂 Abrir carpeta**, **🗑 Eliminar** (lo envía a la **papelera de reciclaje**; se puede recuperar).

> Los botones de las otras apps funcionan si están instaladas en la misma carpeta que HE Rec (por ejemplo, todas dentro de `C:\APPS CLAUDE`).

## 8. Atajos de teclado

Funcionan **en cualquier momento**, aunque HE Rec esté minimizado:

| Tecla | Acción |
|---|---|
| **F9** | Empezar a grabar / terminar y guardar (durante la cuenta regresiva: cancelar) |
| **F10** | Pausar / continuar |
| **F8** | Activar / desactivar el dibujo |
| F5 | Actualizar la lista de grabaciones |
| F1 | Abrir este manual |

Si otra aplicación ya usa alguna de estas teclas, HE Rec lo avisa en la barra inferior y puedes usar los botones.

## 9. Solución de problemas

- **«No se encontró FFmpeg»:** ejecuta `instalar.bat` otra vez.
- **El video sale sin mi voz:** revisa que el micrófono correcto esté elegido y usa **Probar micrófono**. En Windows, *Configuración → Privacidad → Micrófono* debe permitir el acceso a aplicaciones de escritorio.
- **«No se pudo usar la cámara» / la burbuja dice «conectando…»:** cierra otras aplicaciones que usen la cámara (Zoom, Teams, Meet). En *Solo la cámara* no se puede tener abierta la vista previa de la burbuja al mismo tiempo; HE Rec la cierra sola.
- **La barra flotante sale en el video:** tu Windows es anterior a la versión 2004; actualiza Windows o mueve la barra fuera de la zona grabada.
- **El computador se pone lento:** marca *Modo ligero*, baja a 15 cuadros/s o usa calidad *Liviana*.
- **La grabación se detuvo sola:** HE Rec muestra el mensaje de FFmpeg; lo más común es que se desconectó el micrófono o la cámara.

## 10. Historial de versiones

| Versión | Fecha | Cambios |
|---|---|---|
| 0.1 | 11/12/2026 | Primera versión: pantalla completa por monitor, zona o solo cámara; micrófono más sonido del PC; burbuja de cámara; dibujo sobre la pantalla; halo del puntero; cuenta regresiva; pausa; barra flotante que no sale en el video; atajos globales F8, F9 y F10; lista de grabaciones con miniaturas y conexión con HE Video, HE Transcribe y HE Convertir. |

---

Parte de la familia de herramientas HE: [HE Video](https://github.com/hectorescamillamath/hevideo) · [HE Imagen](https://github.com/hectorescamillamath/heimagen) · [HE Animate](https://github.com/hectorescamillamath/heanimate) · [HE Rec](https://github.com/hectorescamillamath/herec) · [HE Transcribe](https://github.com/hectorescamillamath/hetranscribe) · [HE Convertir](https://github.com/hectorescamillamath/heconvertir) · [HE Biblio](https://github.com/hectorescamillamath/hebiblio)

# Editor de imágenes (Blood)

App de escritorio en Blood: abrir imagen (PNG/JPEG/WebP/GIF/BMP),
seleccionar regiones arrastrando, recortar, censurar (negro, pixelado con
tamaño ajustable o difuminado gaussiano), varias regiones pendientes antes
de aplicar, deshacer/rehacer, zoom con rueda y pan, y guardar PNG/JPEG
**siempre sin metadatos ni EXIF**: la imagen se decodifica a píxeles
(aplicando la rotación EXIF) y se recodifica desde cero; ni siquiera queda
la cabecera JFIF. Al guardar o copiar, la app verifica que el resultado no
contenga metadatos y lo confirma en un aviso breve.

Incluye las funciones de la **Snipping Tool de Windows 10** que aplican
sobre una imagen ya abierta:

- **Recorte rectangular** (C) y **de forma libre** (F): trazo cerrado que
  conserva solo el interior; fuera queda transparente en PNG y blanco en
  JPEG. Aplicar recorta la imagen; también puedes copiar o guardar solo
  la selección sin recortar.
- **Pluma** (L) con 7 colores y grosor ajustable, **marcador/resaltador**
  translúcido (R) y **borrador** (E) que quita trazos enteros, como en
  Snipping Tool. Los trazos viven en una capa sobre la imagen, entran en
  deshacer/rehacer y se componen sobre los píxeles al guardar o copiar.
- **Copiar al portapapeles** (Ctrl+C o botón Copiar): copia la selección
  si la hay, si no la imagen completa, como PNG sin metadatos.
- **Pegar** (Ctrl+V): pega una imagen PNG del portapapeles o abre un
  archivo copiado en el explorador.
- **Guardar selección…**: guarda solo la región o forma libre como
  `seleccion-limpia.png`, verificada sin metadatos.

No aplican la captura de ventana/pantalla completa ni el retraso de
Snipping Tool: el editor trabaja sobre una imagen abierta, no captura la
pantalla. Tampoco hay «enviar a» correo.

GUI con BloodHeroUI (HeroUI v3 sobre pkg/ui) vendorizado en vendor/
(v0.1.2, Apache-2.0, ver vendor/NOTICE.md), tema Blood Red oscuro,
principios HIG de Apple y tipografía Inter (fonts/, OFL 1.1). Mantén
fonts/ junto al ejecutable; sin ella se usa la sans del sistema.

## Uso

    editor-imagenes [ruta-de-imagen]

- **Abrir…** (Ctrl+O): diálogo de archivos nativo en Windows/macOS
  (ui.desktop). En Linux pkg/ui no trae diálogo (stub Unsupported), así
  que se usa zenity o kdialog si están instalados; si no, escribe la ruta
  y pulsa «Abrir ruta».
- Portapapeles PNG: nativo en Windows/macOS (ui.desktop). En Linux es
  stub Unsupported, así que se usa xclip (X11) o wl-copy/wl-paste
  (Wayland) si están instalados; sin ellos, copiar/pegar imagen avisa y
  no hace nada. Ctrl+C dentro del campo de ruta copia el texto, como en
  cualquier campo.
- Arrastrar y soltar desde el explorador: pkg/ui no lo soporta
  (capacidad FileDrop reservada, sin API); por eso Ctrl+V y el diálogo.
- Herramientas: Recortar (C), Libre (F), Censurar (B), Pixelar (P),
  Difuminar (D), Pluma (L), Marcador (R), Borrador (E), Mover (M).
  En censura, «Añadir región» acumula varias (máximo 12) y se aplican
  juntas; cada chip ✕ quita una.
- Zoom: rueda sobre el lienzo, botones −/+, tecla 0 o «Ajustar» para
  encajar. Pan: modo Mover arrastrando. Indicador de zoom en %.
- Ctrl+Z deshacer, Ctrl+Shift+Z / Ctrl+Y rehacer (historial de hasta 20
  pasos, con presupuesto de memoria para imágenes grandes).
- Ctrl+N o Esc: limpiar la selección y las regiones pendientes.
  Ctrl+S: guardar PNG limpio.
- Guardar: diálogo con nombre automático `foto-limpia.png` (o `.jpg`) en
  la última carpeta usada, que se recuerda entre sesiones
  (~/.config/editor-imagenes-blood/ o %APPDATA%\editor-imagenes-blood\).
  Cancelar el diálogo no guarda nada; solo sin diálogo disponible guarda
  esa copia automática directamente.

## Compilar

Linux (necesita wgpu-native v29 y clang 19+; primera vez: blood pkg lock && blood load .).
pkg/ui exige que el wrapper de clang viva dentro del prefijo de wgpu-native
(para tratar su include/ como raíz de toolchain); crea
~/.local/wgpu-native/bin/wgpu-clang con:

    #!/bin/sh
    prefix="$HOME/.local/wgpu-native"
    exec clang -fgnu-inline-asm -DUI_LINUX_HAS_WGPU=1 -I"$prefix/include" -L"$prefix/lib" -Wl,-rpath,"$prefix/lib" "$@"

y compila con:

    export PATH="$HOME/.blood/bin:$PATH"
    BLOOD_CC=$HOME/.local/wgpu-native/bin/wgpu-clang blood test
    BLOOD_CC=$HOME/.local/wgpu-native/bin/wgpu-clang blood build -o editor-imagenes

Windows 10/11 (target experimental en Blood 0.x; necesita Clang 16+,
lld-link, MSVC Build Tools C++ y Windows SDK):

    blood build --target x86_64-pc-windows-msvc -o editor-imagenes.exe

El package.lock del repo está pineado a Blood v0.0.26 (2026-12-28), con
el vendor parcheado para esa versión (ver vendor/NOTICE.md). El código
anterior se verificó también en Blood 0.0.29 sin cambios (2026-12-31),
pero las funciones Snipping Tool se compilaron y probaron con el lock
0.0.26; al actualizar el lock a 0.0.29 hay que repetir test/check/lint.
El zip experimental de Windows verificado por CI y el soporte de
.ico/VERSIONINFO vienen de la 0.0.24; el diálogo de archivos nativo de
Windows (IFileDialog) y el portapapeles PNG vienen de pkg/ui/desktop.
El exe de Windows sigue sin compilar ni probar en esta máquina.

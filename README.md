# Editor de imágenes (Blood)

App de escritorio en Blood 0.0.29: abrir imagen (PNG/JPEG/WebP/GIF/BMP),
seleccionar regiones arrastrando, recortar, censurar (negro, pixelado con
tamaño ajustable o difuminado gaussiano), varias regiones pendientes antes
de aplicar, deshacer/rehacer, zoom con rueda y pan, y guardar PNG/JPEG
**siempre sin metadatos ni EXIF**: la imagen se decodifica a píxeles
(aplicando la rotación EXIF) y se recodifica desde cero; ni siquiera queda
la cabecera JFIF. Al guardar, la app verifica que el archivo no contenga
metadatos y lo confirma en un aviso breve.

GUI con BloodHeroUI (HeroUI v3 sobre pkg/ui) vendorizado en vendor/
(v0.1.2, Apache-2.0, ver vendor/NOTICE.md), tema Blood Red oscuro,
principios HIG de Apple y tipografía Inter (fonts/, OFL 1.1). Mantén
fonts/ junto al ejecutable; sin ella se usa la sans del sistema.

## Uso

    editor-imagenes [ruta-de-imagen]

- **Abrir…** (Ctrl+O): diálogo de archivos nativo en Windows/macOS
  (ui.desktop). En Linux pkg/ui no trae diálogo (stub Unsupported), así
  que se usa zenity o kdialog si están instalados; si no, escribe la ruta
  y pulsa «Abrir ruta». Ctrl+V abre un archivo copiado en el explorador.
- Arrastrar y soltar desde el explorador: pkg/ui 0.0.29 no lo soporta
  (capacidad FileDrop reservada, sin API); por eso Ctrl+V y el diálogo.
- Herramientas: Recortar (C), Censurar (B), Pixelar (P), Difuminar (D),
  Mover (M). En censura, «Añadir región» acumula varias y se aplican
  juntas; cada chip ✕ quita una.
- Zoom: rueda sobre el lienzo, botones −/+, tecla 0 o «Ajustar» para
  encajar. Pan: modo Mover arrastrando. Indicador de zoom en %.
- Ctrl+Z deshacer, Ctrl+Shift+Z / Ctrl+Y rehacer (historial de 20).
- Guardar: diálogo con nombre automático `foto-limpia.png` (o `.jpg`) en
  la última carpeta usada, que se recuerda entre sesiones
  (~/.config/editor-imagenes-blood/ o %APPDATA%\editor-imagenes-blood\).
  Sin diálogo disponible guarda esa copia automática directamente.

## Compilar

Linux (necesita wgpu-native 29.0.1.1 en /usr/local y clang 19+; primera vez: blood pkg lock && blood load .):

    export PATH="$HOME/.blood/bin:$PATH"
    BLOOD_CC=$PWD/tools/clang blood test
    BLOOD_CC=$PWD/tools/clang blood build -o editor-imagenes

Windows 10/11 (target experimental en Blood 0.x; necesita Clang 16+,
lld-link, MSVC Build Tools C++ y Windows SDK):

    blood build --target x86_64-pc-windows-msvc -o editor-imagenes.exe

Blood 0.0.26 (2026-12-28) trajo cambios rompientes; el vendor y el editor
están parcheados (ver vendor/NOTICE.md): ui.FieldSelection pasó a
ui.doc.Selection, ui.View exige Msg: std.Storable y las deps directas
deben declararse (ui.tokens). La 0.0.29 no pidió cambios de código. El zip experimental de Windows
verificado por CI y el soporte de .ico/VERSIONINFO vienen de la 0.0.24;
el diálogo de archivos nativo de Windows (IFileDialog) viene de
pkg/ui/desktop.

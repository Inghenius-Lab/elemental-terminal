# Elemental Terminal — Diseño elegido

Diseño 1: cristal verde translúcido, **fondo negro** (elección del usuario, 2026-12-16).

- Fondo negro absoluto, paneles de cristal verde translúcido con blur.
- Pestañas de sesión arriba (main, dev, server, logs), panel de procesos y sistema.
- Prompt calavera verde, sintaxis siempre en verdes con lógica, nada de blanco genérico.
- Teclado completo del sistema visible, con dictado por voz (micrófono) funcional
  dentro de la terminal: entrada de texto normal, sin modo carácter forzado.
- Fila de teclas extra integrada encima del teclado: ESC, CTRL, ALT, flechas, TAB.
- Motor Ghostty: gráficos Kitty y Sixel (imágenes y video), cursor animado,
  ligaduras, enlaces clicables, notificaciones, portapapeles.
- Entrada directa a Arch Linux ARM64 (chroot /data/arch) como sistema predeterminado.
- Mismo paquete com.termux: compatibilidad total con los 8 complementos
  (API, Boot, Widget, Styling, Float, Tasker, X11, GUI).
- Compilación solo en GitHub Actions; APK armeabi-v7a para el realme C11 2021.

## Interfaces intercambiables

La interfaz se puede cambiar cuando se quiera desde Ajustes > Interfaz,
sin recompilar: los 4 diseños vienen incluidos como temas completos
(1 cristal verde fondo negro, 2 minimalista, 3 cyberpunk, 4 circuito vivo),
con colores, paneles y barra propios, y se aplican al instante.

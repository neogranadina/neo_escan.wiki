En esta página trazamos los errores que se van presentando en el desarrollo del aplicativo:

## Error en Qt5

Posible error:

```terminal
qt.qpa.plugin: Could not load the Qt platform plugin "xcb" in "" even though it was found.
This application failed to start because no Qt platform plugin could be initialized. Reinstalling the application may fix this problem.

Available platform plugins are: eglfs, linuxfb, minimal, minimalegl, offscreen, vnc, wayland-egl, wayland, wayland-xcomposite-egl, wayland-xcomposite-glx, webgl, xcb.

Abortado

```

Este problema puede presentarse por varios factores. Por esa razón, es importante identificar exactamente la librería que está causando el problema:

```
export QT_DEBUG_PLUGINS=1
python main.py
```

En caso de que el error sea `(libxcb-util.so.1: no se puede abrir el fichero del objeto compartido: No existe el fichero o el directorio)`, puede intentarse el siguiente método:

```
sudo ln -s /usr/lib/x86_64-linux-gnu/libxcb-util.so.0 /usr/lib/x86_64-linux-gnu/libxcb-util.so.1
```
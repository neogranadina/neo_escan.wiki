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

## Error chdkptpt (las cámaras no cambian de modo)

El mensaje de error en este caso es:

```shell
open_camera_dev: ptp_opensession failed 0x2ff
open_camera_dev:usb_ptp_device_reset(): Device or resource busy
usb_ptp_get_device_status(): Device or resource busy
```

El problema es descrito en [chdkptp Project](https://app.assembla.com/spaces/chdkptp/wiki/Install) >> *Interactions with default software*

Opté por la opción descrita en [este comentario](https://freeklijten.nl/2011/06/04/Mounting-a-Canon-EOS-550d-on-Ubuntu-using-gphoto2#wl-comment-672) y aplicada por este usuario <https://chdk.setepontos.com/index.php?topic=6231.msg100720#msg100720>

TODO: Deshabilitar Gphoto de manera más suave.
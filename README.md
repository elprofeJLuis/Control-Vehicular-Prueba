# Control Vehicular - Edición de prueba

**Control Vehicular - Edición de prueba** es una aplicación Android para organizar y dar seguimiento a vehículos desde un solo lugar, incluso sin conexión a Internet.

Esta edición permite usar la aplicación completa durante **64 días** con el fin de conocerla antes de decidir si deseas continuar con la versión completa.

---

## Funciones

- Administración de vehículos.
- Registro de seguros y coberturas.
- Control de mantenimientos.
- Seguimiento de aceite y llantas.
- Registro de gastos.
- Recordatorios y notificaciones.
- Respaldo y restauración de información.

Todas las funciones están habilitadas durante el periodo de prueba. La aplicación funciona sin conexión: no requiere cuenta ni registro en línea.

---

## Periodo de prueba

- **Duración:** 64 días exactos (64 × 24 horas).
- **Inicio del conteo:** al abrir la aplicación por primera vez en el dispositivo, no al instalarla.
- **Funciones disponibles:** todas, sin restricciones durante el periodo.
- **Al finalizar:** la aplicación muestra una pantalla de finalización con los datos de contacto para solicitar información sobre la versión completa.
- **Datos del usuario:** no se eliminan al vencer el plazo; permanecen guardados en el dispositivo.
- **Respaldos:** la exportación de respaldos sigue disponible después del vencimiento.

### Sobre el contador (información honesta)

El conteo de los 64 días es **local**, gestionado por la propia aplicación en el almacenamiento privado del dispositivo. No interviene ningún servidor, cuenta ni servicio externo. Esto implica limitaciones que conviene conocer:

- El contador se **reinicia si desinstalas la aplicación o borras sus datos**, porque el registro se guarda junto con la aplicación.
- El contador **no se transfiere entre dispositivos**: cada instalación inicia su propio periodo de 64 días.
- El conteo **depende del reloj del dispositivo**. La aplicación neutraliza los retrocesos de fecha (atrasar el reloj no devuelve tiempo ya consumido), pero un reloj adelantado puede acortar el periodo percibido.
- Por su naturaleza local, el contador **no es infalsificable**; no se afirma que sea imposible de evadir. Su propósito es ofrecer un periodo de evaluación justo, no imponer un control técnico estricto.

Agradecemos el uso respetuoso de esta edición de prueba.

---

## Requisitos

- **Android 8.0 (Oreo) o superior.**
- Instalación mediante archivo APK (la aplicación no se distribuye en Google Play).
- **Paquete Android:** `com.mantenimientovehicular.app.trial`
- **Nombre en el dispositivo:** Control Vehicular - Prueba
- **Versión:** 1.0.0-prueba

Al usar un identificador de paquete distinto al de la versión completa, esta edición de prueba puede instalarse **en paralelo** con ella, sin compartir datos ni interferir con la otra instalación.

---

## Instalación

1. Abre la sección [**Releases**](https://github.com/elprofeJLuis/Control-Vehicular-Prueba/releases/tag/v1.0.0-trial-64-days) de este repositorio.
2. Descarga el archivo **`Control-Vehicular-beta.apk`** en el dispositivo Android.
3. Si el archivo se descargó en una computadora, cópialo al teléfono o tableta (por ejemplo, por cable USB o almacenamiento compartido).
4. Abre el archivo APK desde el explorador de archivos del dispositivo.
5. Si el sistema lo solicita, **autoriza temporalmente la instalación desde esa fuente** (Ajustes → Seguridad → Instalar aplicaciones desconocidas, o el aviso que aparezca en pantalla). Android muestra este aviso porque la aplicación se distribuye fuera de Google Play; es normal en la instalación de APK.
6. Confirma la instalación y abre la aplicación. El periodo de 64 días comenzará en ese primer lanzamiento.

> Si el sistema advierte que la aplicación no es compatible con tu versión de Android, verifica que el dispositivo tenga Android 8.0 o superior.

### Verificación de integridad (opcional)

Cada Release incluye el archivo `Control-Vehicular-beta.apk.sha256` con la huella del APK distribuido:

```
453c6bfd3709ab87b278c90c3faa13da65c0f551fd399165a5a366fd5c3076e6
```

Para comprobar que la descarga está íntegra:

```bash
# Linux / macOS (en la carpeta de descarga, junto al archivo .sha256)
sha256sum -c Control-Vehicular-beta.apk.sha256
```

```powershell
# Windows PowerShell
Get-FileHash .\Control-Vehicular-beta.apk -Algorithm SHA256
```

El valor obtenido debe coincidir con la huella anterior.

### Firma de la aplicación

El APK está firmado con la misma clave que la versión completa de Control Vehicular, con el fin de que las futuras actualizaciones de esta edición de prueba puedan instalarse sobre la anterior sin desinstalarla.

- Firmante: `CN=Control Vehicular`
- Algoritmo: RSA 4096 bits
- Esquemas: APK Signature Scheme v2 y v3
- Huella SHA-256 del certificado:
  `7C:09:D2:3D:5E:F3:2B:23:24:ED:8F:E8:45:A7:FA:88:D7:FB:97:C6:22:6B:21:9B:70:E4:58:93:05:8A:A8:67`

---

## Contacto

¿Dudas, comentarios o deseas información sobre la versión completa?

- **Correo electrónico:** [ElprofeJLuis@gmail.com](mailto:ElprofeJLuis@gmail.com)
- **WhatsApp:** [+52 9932 123 046](https://wa.me/529932123046)

También puedes escribir directamente por WhatsApp desde la pantalla de finalización del periodo de prueba.

---

## Nota

Esta edición de prueba es **independiente de la versión completa de Control Vehicular**. Se distribuye únicamente como APK a través de este repositorio, con un identificador de paquete propio y un periodo de uso limitado a 64 días. La versión completa se ofrece por separado.

Este repositorio contiene únicamente la documentación de distribución; **no incluye código fuente** de la aplicación.

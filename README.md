<img src="icono.png" alt="Premium Charge Meter" width="112" height="112">

# Premium Charge Meter

**Beta 0.9.1 para Android · Gratis, sin anuncios y sin cuenta**

Compara tus cargadores y cables en el mismo teléfono. Consulta la corriente y la potencia neta que recibe la batería, registra las cargas y revisa cómo cambia el ritmo a medida que sube el porcentaje.

[**Descargar el APK firmado de la beta 0.9.1**](https://github.com/josedieguezr94/premium-charge-meter-descargas/releases/download/v0.9.1/Premium-Charge-Meter-0.9.1.apk) · [Ver la publicación](https://github.com/josedieguezr94/premium-charge-meter-descargas/releases/tag/v0.9.1) · [Comprobar integridad](https://github.com/josedieguezr94/premium-charge-meter-descargas/releases/download/v0.9.1/Premium-Charge-Meter-0.9.1.apk.sha256)

## Instalar o actualizar

1. Necesitas Android 8.0 o superior. Descarga el archivo con extensión **.apk** desde la publicación oficial de este repositorio.
2. Abre el archivo y revisa la confirmación de Android. Respeta los controles de seguridad y las políticas de tu dispositivo.
3. Para actualizar una beta pública, primero termina la medición, desactiva el registro continuo y guarda una copia en **Más → Datos**. Instala la nueva versión sobre la anterior y revisa tu historial. Si Android indica un conflicto de firma, conserva la instalación anterior.
4. En **Más → Actualizaciones** puedes consultar novedades o activar el aviso diario. Android decide cuándo ejecutar la consulta. La instalación requiere tu confirmación.

Si vienes de una versión privada de desarrollo, su historial pertenece a otra instalación. En una edición de desarrollo que admita respaldos, usa **Más → Datos → Guardar respaldo** y restaura el JSON en la versión pública. Conserva la edición anterior hasta verificar la importación.

## Comparar dos accesorios

- En **Más → Accesorios**, registra los nombres del cargador y el cable. Puedes añadir los puertos, el modelo, notas y una foto.
- Con el teléfono conectado, espera a que la curva se estabilice. Abre **Pruebas**, elige la combinación y registra dos minutos. Repite con el mismo teléfono, cambiando solo un componente.
- Elige los registros A y B para comparar corriente, potencia, nivel de batería, temperatura y uso de pantalla. En **Más → Ranking** podrás comparar tiempos entre porcentajes cuando tengas cargas que cubran los mismos tramos.
- En **Medidor**, toca la curva para examinar una lectura o pulsa la media para cambiar la ventana de tiempo. Abre **Historial** para revisar las sesiones y su cobertura.

## Registro continuo

Actívalo en los ajustes del medidor y permite las notificaciones. El servicio espera la conexión y guarda la sesión al desconectar, también con la interfaz cerrada. En la notificación, **Detener y guardar** cierra esa sesión y **Desactivar** termina el seguimiento. El sistema puede interrumpir el proceso o dejar huecos, especialmente al suspender el teléfono. Después de reiniciar el dispositivo, comprueba el indicador.

En **Más → Avisos y apariencia** puedes elegir avisos de nivel, temperatura, desconexión o potencia baja. Los avisos no controlan el hardware. El widget muestra la hora de la última lectura.

## Qué significan los resultados

Los datos dependen de los sensores que Android ofrece en tu equipo. La app mide la corriente neta de la batería y estima los watts usando su voltaje. Para medir directamente el puerto USB se necesita instrumentación externa. Las estimaciones de capacidad y tiempo pueden variar. Evita comparar pruebas realizadas con niveles de batería, temperaturas o usos de pantalla muy distintos.

**Beta en evaluación.** Si encuentras un problema, abre una [incidencia](https://github.com/josedieguezr94/premium-charge-meter-descargas/issues) con el modelo del teléfono, versión de Android y pasos para reproducirlo. No publiques copias de seguridad, fotos personales ni datos privados.

## Privacidad

La aplicación guarda el historial, las preferencias y las fotos de accesorios en el dispositivo. No incluye publicidad ni analítica de terceros. Las mediciones funcionan sin conexión. Si buscas novedades o activas el aviso diario, la aplicación consulta las publicaciones de este repositorio mediante la API de GitHub. GitHub recibe los datos habituales de conexión, incluida la dirección IP. La consulta no envía tu historial ni fotos.

Los archivos JSON y CSV que exportes se guardan sin cifrar en el destino que elijas. El JSON incluye las sesiones guardadas, sus muestras y los accesorios con sus fotos. Protege esas copias. Al desinstalar se eliminan los datos internos. Las copias que hayas exportado siguen en sus destinos.

## Identificación de la descarga

- Aplicación · `cl.josedieguez.premiumchargemeter`
- Versión · 0.9.1, código 10
- Certificado de firma SHA-256 · `7ca54cea646e289747f12d557db1fa27f13aa1e371cf97be4311039bf1a2db87`
- APK SHA-256 · `89641af39ce21537860c6b8d55fa8daae31c483324ba2199830f24ce1370d7ac`

Este repositorio contiene las instrucciones y distribuye las versiones oficiales de la aplicación. Los archivos automáticos «Source code» de GitHub contienen la documentación del repositorio. Para instalar utiliza el APK.

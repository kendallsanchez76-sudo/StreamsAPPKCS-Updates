# Actualizaciones de StreamsAPPKCS

El código está en el repositorio privado [StreamsAPPKCS](https://github.com/kendallsanchez76-sudo/StreamsAPPKCS). La app consulta la fuente configurada en `APP_UPDATE_URL`, que admite un repositorio de distribución con GitHub Releases o un manifiesto JSON por HTTPS. Los dispositivos necesitan poder acceder al manifiesto y al APK.

## Compilar desde Windows

Ejecuta desde la raíz del proyecto y sustituye la URL de ejemplo por la fuente de distribución:

```powershell
.\tools\compilar-actualizacion.ps1 -Version 1.0.1 -Codigo 2 -UrlActualizaciones https://updates.example.invalid/update.json
```

El script ejecuta las pruebas, compila el APK de release y muestra su SHA-256. El archivo queda en `build/actualizaciones/1.0.1/StreamsAPPKCS.apk`. Usa el certificado del APK de depuración anterior, mediante el almacén local `.android/debug.keystore`. Para que Android instale una actualización sobre la versión anterior, el identificador de la aplicación y la firma deben coincidir. Conserva ese almacén fuera de Git.

## Publicación automática

GitHub Actions prepara una actualización cuando se sube una etiqueta anotada estable, como `v1.1.0`, para un commit de `main`. Reserva una etiqueta para cambios que quieras distribuir, por ejemplo un catálogo nuevo, un rediseño o una mejora importante de rendimiento. El texto de la etiqueta se publica como notas de la versión. Los cambios normales en `main` se pueden acumular hasta la siguiente versión.

El flujo de la rama privada requiere estas variables y secretos de GitHub Actions:

| Nombre | Tipo | Contenido |
| --- | --- | --- |
| `STREAMS_UPDATE_REPOSITORY` | Variable | `propietario/repositorio` del repositorio público de descargas, separado del código |
| `STREAMS_SIGNING_CERT_SHA256` | Variable | Huella SHA-256 del certificado del APK instalado |
| `STREAMS_SIGNING_KEYSTORE` | Secreto | Almacén de firma compatible, codificado en Base64 |
| `STREAMS_RELEASES_TOKEN` | Secreto | Token limitado al repositorio de descargas con permiso **Contents: Read and write** |

El flujo ejecuta las pruebas unitarias, firma el APK, verifica su certificado y publica el APK y las notas en GitHub Releases. Para verificar solo la compilación, ejecuta el flujo manualmente desde **Actions**: `workflow_dispatch` no publica nada. Para distribuir una versión, sube una etiqueta anotada `vMAJOR.MINOR.PATCH` que apunte a un commit de `main`.

### Reparar el token de publicación

Si una publicación falla con `401 Bad credentials`, comprueba que el secreto `STREAMS_RELEASES_TOKEN` siga vigente y tenga acceso al repositorio de descargas. Una ejecución manual solo comprueba pruebas, compilación y firma; no valida ni publica la release.

1. En GitHub, crea un token de acceso granular para el propietario del repositorio y limita su acceso al repositorio `StreamsAPPKCS-Updates`.
2. Dale permiso de repositorio **Contents: Read and write**. El repositorio de distribución debe ser público para que los dispositivos puedan descargar las versiones.
3. En el repositorio de código `StreamsAPPKCS`, abre **Settings → Secrets and variables → Actions → Repository secrets**.
4. Edita `STREAMS_RELEASES_TOKEN` y reemplaza el valor por el token nuevo. No lo guardes en el código ni lo compartas en mensajes.
5. Ejecuta el workflow manual para comprobar pruebas, compilación y firma. Esa ejecución no publica.
6. Para publicar, sube una nueva etiqueta anotada sobre un commit de `main`. No reutilices una versión que ya tenga una release publicada.

El workflow valida el token, que el repositorio de destino sea público y que el token pueda publicar en él antes de configurar Java y compilar. Si vuelve a fallar, revisa el primer paso **Validar acceso al repositorio de descargas** en el log de Actions; el mensaje indica si el token no es válido, el destino no es público o falta permiso de escritura.

## Instalaciones existentes

- En esta versión, abre **Ajustes → Actualizaciones**. Ahí puedes buscar versiones, consultar las notas, descargar e instalar.
- En la versión anterior, abre **Ajustes → Acerca de**, toca siete veces la versión y guarda la URL en **Origen de actualizaciones**.
- La comprobación al abrir la app está habilitada por defecto. Android solicita confirmación para instalar.

## Servidor con manifiesto JSON

Sube primero el APK versionado y después actualiza el manifiesto con `versionCode`, `versionName`, `apkUrl` y `sha256`. Incrementa la versión y el código en cada publicación.

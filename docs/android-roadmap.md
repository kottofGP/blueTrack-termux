# BlueTrack Android: estado y siguientes funciones

## Objetivo

BlueTrack será la interfaz móvil para consultar vehículos y sus ubicaciones.
SystemStar recibe y procesa posiciones GPS; BlueTrack debe mostrarlas a través
de su propio servicio/API. La app Android no debe conectarse directamente a la
base de datos de SystemStar ni incluir en el APK tokens compartidos del
servidor.

## Incluido en el APK debug actual

- Navegación local: login, dashboard, lista de vehículos y detalle.
- Métricas de demostración.
- Actualización manual de la lista.
- Tema visual oscuro y branding básico de BlueTrack.
- Repositorios de autenticación y vehículos simulados.
- Workflow de GitHub Actions que compila el APK debug y lo publica como
  artefacto descargable junto con su checksum.

El login acepta cualquier usuario y contraseña no vacíos. Los vehículos y sus
posiciones son datos simulados; no representan dispositivos reales ni una
respuesta de SystemStar. El APK generado es para evaluación, no para
distribución a clientes.

## Pendiente para conectar SystemStar

1. **Contrato móvil de BlueTrack:** verificar el mecanismo de sesión/login y
   las rutas disponibles para listar vehículos y obtener sus posiciones en el
   API de BlueTrack. No inventar rutas o formatos; documentar y probar el
   contrato antes de implementarlo.
2. **Datos reales de flota:** reemplazar `MockAuthRepository` y
   `MockVehicleRepository` con implementaciones de red que respeten las
   interfaces de dominio, sesión, errores y permisos por usuario.
3. **Ubicaciones procesadas:** mapear la respuesta de BlueTrack a
   `PositionRepository` y `Position`, asociando la posición al ID del
   dispositivo asignado al vehículo. El token de lectura de SystemStar debe
   permanecer en el servidor de BlueTrack; nunca se debe incrustar en la app.
4. **Mapa en la app:** elegir e integrar el proveedor de mapas y mostrar los
   vehículos sobre posiciones reales, con estados de actualización, ubicación
   obsoleta y desconexión.
5. **Actualización de posiciones:** definir el intervalo, cancelación al salir
   de pantalla y manejo de fallos/reintentos sin bloquear la interfaz.
6. **Pruebas de integración:** verificar login, permisos de acceso a la flota,
   asociación vehículo-dispositivo, posición reciente y errores de red contra
   un entorno de prueba.
7. **Release de producción:** definir firma de distribución, almacenamiento
   de la clave fuera del repositorio, flujo de releases y revisión de seguridad.

## Fuera del APK BlueTrack

La app/emisor Android de SystemStar que obtiene la ubicación del teléfono es un
cliente distinto. Su tarea es enviar la ubicación con consentimiento a
SystemStar. El APK BlueTrack de este repositorio tiene como finalidad consultar
y mostrar la información de flota autorizada, no sustituir a ese emisor.

## Generación del artefacto de prueba

El workflow `.github/workflows/android-apk.yml` publica
`BlueTrack-debug.apk` y `BlueTrack-debug.apk.sha256` en la ejecución de GitHub
Actions durante 14 días. Para pedir una compilación manual:

1. Abre **Actions → Android APK** en GitHub.
2. Selecciona **Run workflow** en la rama que quieras probar.
3. Espera a que el job **Build installable debug APK** termine correctamente.
4. Descarga `BlueTrack-android-debug-*` desde **Artifacts**.

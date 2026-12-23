# Autenticación y trazabilidad

La demo web publicada continúa usando datos ficticios guardados en `localStorage`. No autentica usuarios ni sincroniza sus cambios. Estos archivos definen el siguiente paso de backend; no están conectados ni desplegados.

## Acceso previsto

- Activar Google como proveedor de Firebase Authentication.
- Un inicio de sesión confirma quién es la cuenta; no la habilita automáticamente. Las reglas exigen un documento `members/{uid}` con `active: true` y un rol `publisher` o `admin`.
- No permitir que una persona cree o modifique su propio rol. Un administrador existente o un proceso de confianza debe dar de alta las membresías. El primer administrador se crea desde un entorno administrativo confiable, nunca desde el cliente.
- Los publicadores habilitados pueden leer todos los edificios y sus timbres. Pueden registrar resultados estructurados en cualquier edificio, pero no cambiar direcciones, edificios, cuentas ni roles.
- Los administradores mantienen el directorio y las membresías. Los eventos de timbres son de solo lectura después de crearse.

## Esquema que esperan las reglas

- `members/{uid}`: `active`, `role`, `displayName`.
- `publicProfiles/{uid}`: solo `displayName`, visible a miembros activos para que el historial pueda mostrar quién actuó sin exponer correos.
- `buildings/{buildingId}`: datos del territorio, incluida la dirección y la cantidad de pisos.
- `buildings/{buildingId}/units/{unitId}`: `status`, `updatedAt` y `lastEventId`.
- `buildings/{buildingId}/events/{eventId}`: `actorUid`, `unitId`, `previousStatus`, `newStatus` y `createdAt`.

Cada cambio de timbre debe escribirse como una operación atómica que actualice la unidad y agregue el evento. `createdAt` y `updatedAt` deben enviarse con `serverTimestamp()`. Las reglas verifican que el UID autenticado sea el actor y enlazan el evento nuevo con el cambio de estado. No guardar nombres de residentes, observaciones libres ni creencias.

## Configuración pendiente

1. Crear/seleccionar un proyecto Firebase y registrar las aplicaciones web y móvil.
2. Habilitar Google en Authentication y configurar los dominios autorizados.
3. Crear Firestore, cargar las membresías y los territorios, y desplegar `firestore.rules`.
4. Conectar los SDK del cliente y la pantalla de acceso; probar altas no autorizadas, cambios permitidos, auditoría inmutable y uso sin conexión en Emulator Suite antes de usar datos reales.

Las reglas de este directorio son un diseño inicial y todavía no fueron validadas por el emulador de Firebase. La persistencia offline también requiere pruebas específicas: un dispositivo desconectado puede conservar cambios pendientes y no conocer de inmediato una revocación de acceso.

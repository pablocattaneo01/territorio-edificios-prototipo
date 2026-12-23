# Territorio · prototipo local

Prototipo navegable para la gestión de edificios y timbres. Los datos de ejemplo son ficticios. La interfaz conserva los cambios en `localStorage` del navegador y no usa Firebase ni autentica cuentas.

## Verlo

1. Abrí `dist/index.html` en un navegador o servilo localmente desde la carpeta del proyecto.
2. Usá el selector superior para recorrer **Vista publicador**, **Vista colaborador** y **Vista administrador**.
3. Para probar carga, entrá como colaborador y elegí **Nuevo edificio**. El formulario parte de 8 niveles totales con PB incluida y A–F en cada nivel; podés personalizar niveles y departamentos. El código T-XX se calcula al guardar.
4. Cambiá a administrador para asignar el edificio a una persona y definir inicio y fin. Desde Asignaciones podés cambiar fechas o finalizar y consultar el historial.
5. Como publicador, el directorio muestra todos los edificios. Los que tienen otro responsable indican **Asignado a…** y quedan en consulta. Los timbres disponibles registran estado, persona y fecha en este navegador.

## Límites de esta demo

- El selector de roles solo simula vistas; no es control de acceso. Cualquiera que abra el prototipo puede cambiar de rol.
- Los datos solo existen en este navegador. No se comparten entre dispositivos, no sincronizan offline y no deben cargarse direcciones reales.
- La geolocalización solo se muestra localmente con permiso del navegador; no se guarda.
- Las reglas de Firebase en `firebase/firestore.rules` son una propuesta pendiente de validación en Emulator Suite. No están conectadas a la página.
- El historial de cambios y asignaciones local no reemplaza una auditoría protegida del servidor.

## Archivos

- `dist/index.html`: aplicación de demostración.
- `firebase/firestore.rules`: esquema de seguridad propuesto.
- `firebase/README.md`: roles, datos esperados y tareas antes de usar datos reales.

# Vacaciones EVA

Solicitud de vacaciones — EVA | ConMet de México.

Aplicación web estática, responsive para celular y PC, sin backend ni base de datos. Abre `index.html` en el navegador.

## Interfaces

- **Calendario de disponibilidad** — página principal. Calendario mensual con quién está de vacaciones, disponibilidad por día y turno, detalle por día y próximas vacaciones.
- **Usuario** — formulario para solicitar vacaciones: número de nómina, nombre completo, departamento (SMED, RESINAS, PROCESOS), turno (T1 o T2), fecha de inicio, fecha de regreso, días disponibles y observaciones. Muestra días disponibles, solicitados y restantes, y la lista de "Mis solicitudes" con su folio (`VAC-2026-001`, etc.).
- **Aprobación (supervisor)** — página aparte dentro de la misma app (`#/aprobacion`), solo para el supervisor. Lista de solicitudes pendientes con Aprobar, Rechazar y Cancelar, y lista de solicitudes resueltas.

## Reglas

1. El turno (T1 o T2) es obligatorio en la solicitud.
2. No se pueden solicitar los mismos días si alguien del mismo departamento y mismo turno ya los tiene solicitados (pendiente o aprobada). Mismo departamento con turno distinto, sí se puede.
3. Máximo 2 personas por día y turno, siempre de departamentos distintos. Se revisa al enviar la solicitud y al aprobar. Las solicitudes rechazadas o canceladas no cuentan.
4. En Aprobación se puede cancelar una solicitud pendiente o aprobada; al cancelar se liberan los días y alguien más los puede solicitar.
5. La página principal es el Calendario de disponibilidad, para revisar disponibilidad antes de solicitar.
6. Recomendación: pedir con al menos 15 días de anticipación, revisar primero el calendario y evitar lunes y viernes de quincena. El formulario sugiere fechas alternativas cuando hay conflicto.

## Datos

Todo vive solo en la sesión del navegador: al recargar la página las solicitudes capturadas se pierden. No hay base de datos ni usuarios guardados; la información la captura el propio usuario en cada solicitud.

## Uso

1. Abre el calendario y revisa la disponibilidad.
2. En Usuario, llena el formulario y envía la solicitud.
3. En Aprobación, el supervisor aprueba, rechaza o cancela la solicitud.

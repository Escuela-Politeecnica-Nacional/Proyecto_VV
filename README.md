Link de proyecto: https://xbsoftware.com/case-studies-webdev/online-appointment-scheduling-system-for-salons/?utm_source=chatgpt.com

> # Proyecto_VV: Sistema de Programación de Citas para Salones de Belleza 
  # Cambio de Gestión por Programación

## Visión del Producto
**Para** clientes del salón de belleza y empleados del salón
**quienes** dependen actualmente de un agendamiento en papel sin atención continua 24/7, exponiéndose a perder clientes cuando el empleado está ocupado o fuera del horario de atención y a no obtener respuesta hasta el día siguiente,
**el** sistema de agendamiento del salón **es una** aplicación web de gestión de citas
**que** permite consultar disponibilidad real, agendar o reagendar, incluso fuera del horario de atención, cancelar y extender citas en tiempo real con notificación al cliente y listado de opciones.
**A diferencia de** llevar el agendamiento en papel con atención limitada al horario presencial y disponibilidad del empleado,
**nuestro producto** habilita el agendamiento en cualquier hora del día sin esperar al siguiente día hábil, notifica cambios o cancelaciones con opciones para el cliente y registra la trazabilidad mensual de citas completadas dentro del alcance de clientes y empleados del salón.

**Atributos de calidad:**
| atributo de calidad | cumple? |
| --- | --- |
| correctitud | ✓|
| completitud | ✓|
| exactitud | ✓|
| consistencia | |
| testabilidad | ✓|
| legibilidad | ✓|

## Objetivos
- Obj 1: Lograr que al menos el 30 % de los agendamientos y reagendamientos se completen en la aplicación web fuera del horario presencial o cuando un empleado esté ocupado, confirmando el turno al instante sin esperar respuesta hasta el día siguiente.

- Obj 2: Lograr que el 100 % de las citas canceladas actualicen su estado y liberen o reajusten el horario en la agenda en menos de 1 minuto, evitando citas duplicadas o huecos sin reflejar en la disponibilidad.

- Obj 3: Disminuir en al menos un 25 % los agendamientos perdidos por falta de respuesta o disponibilidad inmediata del personal respecto al registro en papel.

**Atributos de calidad:**
| atributo de calidad | cumple? |
| --- | --- |
| correctitud | ✓|
| completitud | ✓|
| exactitud | ✓|
| consistencia | ✓|
| testabilidad | ✓|
| legibilidad | ✓|

## Capabilities
**Propuesta 1**
- Visualizar disponibilidad real en la web, agendar o reagendar citas en cualquier hora (incluyendo fuera del horario de atención) y cancelar citas sin esperar respuesta hasta el día siguiente.

- Revisar los agendamientos programados, extender en tiempo real la duración de citas cuando sea necesario y cancelar citas.

- Notificar al cliente ante cancelaciones o modificaciones, presentar un listado de opciones horarias y registrar si el cliente acepta el nuevo horario.

**Propuesta 2**

- [ ] CAP 01: Consulta de disponibilidad en tiempo real.

- [ ] CAP 02: Agendamiento de citas (24/7, incluyendo fuera de horario de atención).

- [ ] CAP 03: Consulta de agenda de citas del empleado.

- [ ] CAP 04: Extensión de citas en tiempo real.

- [ ] CAP 05: Notificación de citas.

- [ ] CAP 06: Generación de horarios alternativos. (Revisar)

**Atributos de calidad:**
| atributo de calidad | cumple? |
| --- | --- |
| correctitud | ✓|
| completitud | ✓|
| exactitud | ✓|
| consistencia | ✓|
| testabilidad | ✓|
| legibilidad | ✓|

## Matriz de trazabilidad: Objetivos - Capabilities

| Capability | Obj 1 | Obj 2 | Obj 3 | Obj 4 | Obj 5 |
|------------|:-----:|:-----:|:-----:|:-----:|:-----:|
| CAP 01     |   X   |       |       |       |   X   |
| CAP 02     |   X   |       |       |       |   X   |
| CAP 03     |   X   |       |       |       |   X   |
| CAP 04     |       |   X   |       |       |       |
| CAP 05     |       |   X   |       |       |   X   |
| CAP 06     |       |   X   |       |       |       |
| CAP 07     |       |       |   X   |       |       |
| CAP 08     |       |       |   X   |       |       |
| CAP 09     |       |       |   X   |       |       |
| CAP 10     |       |       |   X   |       |       |
| CAP 11     |       |       |       |   X   |   X   |
| CAP 12     |       |       |       |   X   |   X   |
| CAP 13     |       |       |       |       |   X   |
| CAP 14     |       |       |       |       |   X   |

## Features

- [ ] FEA 01: Reserva de citas por parte del cliente.
- [ ] FEA 02: Reserva de citas por parte del empleado.
- [ ] FEA 03: Reprogramación de citas.
- [ ] FEA 04: Cambio de servicio de una cita.
- [ ] FEA 05: Cancelación de citas por parte del cliente.
- [ ] FEA 06: Cancelación de citas por parte del empleado.
- [ ] FEA 07: Registro de horarios laborales.
- [ ] FEA 08: Modificación de horarios laborales.
- [ ] FEA 09: Registro de vacaciones y ausencias.
- [ ] FEA 10: Consulta de fechas y horarios disponibles.
- [ ] FEA 11: Consulta de disponibilidad por especialista.
- [ ] FEA 12: Asignación de especialistas.
- [ ] FEA 13: Reasignación de especialistas.
- [ ] FEA 14: Registro de clientes.
- [ ] FEA 15: Actualización de información de clientes.
- [ ] FEA 16: Consulta de información de clientes.
- [ ] FEA 17: Registro de empleados.
- [ ] FEA 18: Actualización de información de empleados.
- [ ] FEA 19: Consulta de información de empleados.
- [ ] FEA 20: Desactivación de empleados.
- [ ] FEA 21: Registro de servicios.
- [ ] FEA 22: Actualización de información de servicios.
- [ ] FEA 23: Desactivación de servicios.
- [ ] FEA 24: Registro de establecimientos.
- [ ] FEA 25: Actualización de información de establecimientos.
- [ ] FEA 26: Desactivación de establecimientos.
- [ ] FEA 27: Notificación de confirmación de citas.
- [ ] FEA 28: Notificación de modificación de citas.
- [ ] FEA 29: Notificación de cancelación de citas.
- [ ] FEA 30: Envío de recordatorios de próximas citas.
- [ ] FEA 31: Consulta de servicios por establecimiento.
- [ ] FEA 32: Consulta de especialistas por servicio.
- [ ] FEA 33: Consulta del historial de citas del cliente.
- [ ] FEA 34: Consulta de detalles de citas anteriores.

## Matriz de trazabilidad: Capabilities - Features

| Capability | Features relacionadas          |
|------------|--------------------------------|
| CAP 01     | FEA 01, FEA 02                 |
| CAP 02     | FEA 03, FEA 04                 |
| CAP 03     | FEA 05, FEA 06                 |
| CAP 04     | FEA 07, FEA 08, FEA 09         |
| CAP 05     | FEA 10, FEA 11                 |
| CAP 06     | FEA 12, FEA 13                 |
| CAP 07     | FEA 14, FEA 15, FEA 16         |
| CAP 08     | FEA 17, FEA 18, FEA 19, FEA 20 |
| CAP 09     | FEA 21, FEA 22, FEA 23         |
| CAP 10     | FEA 24, FEA 25, FEA 26         |
| CAP 11     | FEA 27, FEA 28, FEA 29         |
| CAP 12     | FEA 30                         |
| CAP 13     | FEA 31, FEA 32                 |
| CAP 14     | FEA 33, FEA 34                 |
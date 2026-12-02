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

## Objetivos
- Obj 1: Facilitar la reserva, modificación y cancelación de citas.
- Obj 2: Optimizar la organización de horarios y la disponibilidad del personal.
- Obj 3: Centralizar la información de clientes, empleados, servicios y establecimientos.
- Obj 4: Facilitar la comunicación entre los establecimientos y sus clientes.
- Obj 5: Mejorar la experiencia de los clientes en la gestión de sus citas.

## Capabilities

- [ ] CAP 01: Reserva de citas.
- [ ] CAP 02: Modificación de citas.
- [ ] CAP 03: Cancelación de citas.
- [ ] CAP 04: Gestión de horarios del personal.
- [ ] CAP 05: Consulta de disponibilidad de especialistas.
- [ ] CAP 06: Asignación de especialistas a citas.
- [ ] CAP 07: Gestión de clientes.
- [ ] CAP 08: Gestión de empleados.
- [ ] CAP 09: Gestión de servicios.
- [ ] CAP 10: Gestión de establecimientos.
- [ ] CAP 11: Notificación de citas.
- [ ] CAP 12: Recordatorios de citas.
- [ ] CAP 13: Consulta de servicios y especialistas.
- [ ] CAP 14: Consulta del historial de citas.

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
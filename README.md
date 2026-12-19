## Solicitud de cambio CR-01

**Solicitante:** Product Owner / cliente (Rocanet)
**Fecha de solicitud:** 19/12/2026 (corte del 50 % del proyecto, día 50 de 101)
**Tipo de cambio:** Cambio de alcance (no contemplado en la línea base)
**Prioridad:** Media
**Etiquetas:** `CR-01`, `cambio-alcance`

### Descripción
Incorporar en la interfaz de usuario un módulo de exportación de reportes en formato PDF y Excel.

### Justificación
El cliente requiere llevar los reportes fuera del sistema para su análisis y presentación. El cambio no estaba en el alcance inicial.

### Esfuerzo estimado
| Actividad | Responsable | Horas |
|---|---|---|
| CR-01a: Desarrollo de exportación PDF/Excel | Joel Bailón | 16 h |
| CR-01b: Pruebas QA de exportación | Adriana Mejía | 4 h |
| **Total** | | **20 h** |

### Impacto en cronograma
- Tarea afectada: T10 – Consulta de estado y reabertura de tickets (ruta paralela con holgura).
- Incremento: 10 % de la duración total = 10.1 días.
- Holgura libre de T10: 10 días.
- Resultado: el exceso es de 0.1 día. Como máximo desplaza la entrega un día laborable (de 19/01/2027 a 20/01/2027), dentro de la fecha de compromiso del 30/01/2027.

### Impacto en costo
- Costo directo: $216.00 (16 h × $11.00 + 4 h × $10.00)
- Costo indirecto (3 %): $6.48
- **Costo total: $222.48**

### Origen de fondos
La reserva de contingencia ($872.42) ya está superada por la variación de costo al corte (–$1,124.88). Se requiere aprobación del Sponsor (Gerente de TI de Rocanet) con cargo a la reserva de gestión. El BAC pasaría de $9,596.60 a $9,819.08.

### Relaciones
- Se relaciona con: T10
- Seguimiento en Jira: SCRUM-48 (Sprint 5)

### Criterios de aceptación
- [ ] El usuario puede exportar reportes en PDF desde la interfaz.
- [ ] El usuario puede exportar reportes en Excel desde la interfaz.
- [ ] Las exportaciones pasan las pruebas de QA (CR-01b).

### Estado
- [ ] Pendiente de aprobación del Sponsor

- [ ] 
SISTEMA DE GESTION Y MONITOREO DE REQUERIMIENTOS DE TI
Sistema web de gestión y monitoreo de requerimientos de TI para Rocanet, con clasificación automática de tareas mediante IA (NLP), control de acceso basado en roles (RBAC) y dashboard de indicadores KPI para optimizar la asignación y resolución de solicitudes.

Integrantes del equipo:

Alcívar Paredes Luis Eduardo: Analista de Negocio (BA) 
Alcívar Santander Steven Sebastián: Gerente de Proyecto (PM) 
Amundaray Chávez José Ángel: Arquitecto de Software   
Bailón Loor Joel Orlando: Especialista UI/UX       
Enrrique Moreira David Salomón: Especialista DevOps      
Mejía Saldarriaga Adriana Monserrate: Especialista QA          


Estrategia de ramas GitFlow:
main: Contiene las versiones estables del proyecto.
develop: Integra los avances antes de incorporarlos a la versión estable.
funcionalidad/registro-requerimientos: Desarrolla la funcionalidad de registro de requerimientos.
version/entrega-inicial: Prepara y valida la entrega inicial del proyecto.

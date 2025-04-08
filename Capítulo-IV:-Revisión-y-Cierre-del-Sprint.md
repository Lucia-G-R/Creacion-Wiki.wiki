
Como equipo Scrum, queremos llevar a cabo la revisión y cierre del Sprint para evaluar el trabajo realizado, recibir feedback, mejorar el proceso y planificar el próximo Sprint.
# Realizar la Revisión del Sprint
Como Scrum Master, quiero organizar la Revisión del Sprint con los interesados para demostrar el trabajo completado y recibir feedback.
## Programar la reunión de Revisión del Sprint en el calendario
Agendar la reunión en la herramienta utilizada por el equipo (Google Calendar, Microsoft Teams, Zoom, etc.).
## Preparar la lista de historias de usuario completadas
Identificar todas las historias de usuario en estado "Done" en Jira para presentarlas en la reunión.
## Enviar invitaciones a los interesados
Notificar a los stakeholders, Product Owner y equipo de desarrollo sobre la fecha y hora de la revisión.
## Realizar la reunión y documentar feedback
Llevar a cabo la revisión, presentar el incremento desarrollado y registrar los comentarios y observaciones recibidas.
# Demostrar el Incremento Desarrollado
Como equipo de desarrollo, queremos demostrar el incremento desarrollado para validar que cumple con la Definición de Hecho.
## Configurar un ambiente de demostración
Preparar un entorno donde se pueda mostrar el incremento desarrollado en funcionamiento.
## Ejecutar pruebas para verificar que todo funciona correctamente
Realizar pruebas de aceptación en cada funcionalidad para asegurar que cumple con los requisitos.
## Presentar las funcionalidades terminadas a los interesados
Explicar cada funcionalidad terminada y mostrar su funcionamiento en vivo durante la reunión.
## Documentar las observaciones recibidas
Registrar los comentarios y sugerencias de los interesados para futuras mejoras.
# Realizar la Retrospectiva del Sprint
Como Scrum Master, quiero facilitar la Retrospectiva del Sprint para analizar lo que funcionó bien, lo que se puede mejorar y definir acciones para el siguiente Sprint.
## Elegir el formato de la retrospectiva
Seleccionar una técnica como Start/Stop/Continue, 4Ls o Mad/Sad/Glad para guiar la conversación.
## Facilitar la reunión de retrospectiva
Guiar al equipo en la discusión sobre qué salió bien, qué salió mal y qué se puede mejorar.
## Documentar los resultados de la retrospectiva
Registrar las ideas y conclusiones en Confluence o en Jira para su seguimiento.
## Crear tickets en Jira con las mejoras propuestas
Generar tareas para implementar las mejoras en futuros sprints
# Documentar Mejoras y Ajustar la Planificación Futura
Como equipo Scrum, queremos documentar las mejoras identificadas y ajustar la planificación del próximo Sprint para optimizar el flujo de trabajo.
## Registrar los aprendizajes y mejoras en Confluence
Documentar los puntos clave de la retrospectiva y mejoras identificadas en un espacio compartido del equipo.
## Crear tareas en Jira para implementar mejoras
Generar tickets en Jira para aplicar las mejoras en procesos, herramientas o metodologías.
## Ajustar la planificación del siguiente Sprint
Modificar el backlog y priorizar historias de usuario según los aprendizajes del Sprint anterior.

```mermaid
graph TD;
A[Revisión y Cierre del Sprint] --> B[Realizar la Revisión del Sprint];
A --> C[Demostrar el Incremento Desarrollado];
A --> D[Realizar la Retrospectiva del Sprint];
A --> E[Documentar Mejoras y Ajustar la Planificación Futura];

B --> B1[Programar la reunión de Revisión del Sprint en el calendario];
B --> B2[Preparar la lista de historias de usuario completadas];
B --> B3[Enviar invitaciones a los interesados];
B --> B4[Realizar la reunión y documentar feedback];

C --> C1[Configurar un ambiente de demostración];
C --> C2[Ejecutar pruebas para verificar que todo funciona correctamente];
C --> C3[Presentar las funcionalidades terminadas a los interesados]
C --> C4[Documentar las observaciones recibidas]

D --> D1[Elegir el formato de la retrospectiva];
D --> D2[Facilitar la reunión de retrospectiva];
D --> D3[Documentar los resultados de la retrospectiva];
D --> D4[Crear tickets en Jira con las mejoras propuestas];

E --> E1[Registrar los aprendizajes y mejoras en Confluence];
E --> E2[Crear tareas en Jira para implementar mejoras ];
E --> E3[Ajustar la planificación del siguiente Sprint ];

%% Colores
style A fill:#81D4FA,stroke:#0288D1,stroke-width:2px
style B fill:#A5D6A7,stroke:#388E3C,stroke-width:2px
style C fill:#FFF59D,stroke:#FBC02D,stroke-width:2px
style D fill:#FFCDD2,stroke:#D32F2F,stroke-width:2px
style D fill:#D1C4E9,stroke:#673AB7,stroke-width:2px
style B1 fill:#C8E6C9,stroke:#A5D6A7,stroke-width:2px
style B2 fill:#C8E6C9,stroke:#A5D6A7,stroke-width:2px
style B3 fill:#C8E6C9,stroke:#A5D6A7,stroke-width:2px
style C1 fill:#FFF9C4,stroke:#FFF59D,stroke-width:2px
style C2 fill:#FFF9C4,stroke:#FFF59D,stroke-width:2px
style C3 fill:#FFF9C4,stroke:#FFF59D,stroke-width:2px
style D1 fill:#FFEBEE,stroke:#FFCDD2,stroke-width:2px
style D2 fill:#FFEBEE,stroke:#FFCDD2,stroke-width:2px
style D3 fill:#FFEBEE,stroke:#FFCDD2,stroke-width:2px
style E1 fill:#EDE7F6,stroke:#D1C4E9,stroke-width:2px
style E2 fill:#EDE7F6,stroke:#D1C4E9,stroke-width:2px




# Automatización de Jira con GitHub Actions

## Descripción
Este proyecto automatiza la actualización de tickets de Jira
cuando se realiza un push a GitHub.

## Funcionamiento
El pipeline detecta la clave de Jira en el nombre de la rama
o en el mensaje del commit.

Si encuentra una clave válida:
1. Agrega un comentario con el autor, rama, mensaje y enlace del commit.
2. Cambia el estado del ticket a Code Review.
3. Asigna automáticamente un Code Reviewer.

Si no encuentra una clave, termina correctamente sin modificar Jira.

## Tecnologías
- Git y GitHub
- GitHub Actions
- Jira Cloud
- API REST de Jira
- Python

## Secrets necesarios
Los siguientes secretos se configuran en GitHub Actions:

- JIRA_API_TOKEN
- JIRA_EMAIL
- JIRA_BASE_URL
- JIRA_REVIEWER_ID

Por seguridad, nunca se publican sus valores.

## Pruebas

### Prueba 1
Rama: feature/JG-1-prueba

Resultado: el ticket JG-1 recibió un comentario,
cambió a Code Review y se asignó el revisor correctamente.

### Prueba 2
Rama: prueba-sin-ticket

Resultado: el pipeline terminó correctamente y no
realizó modificaciones en Jira.

## Autor
Warling Garcia

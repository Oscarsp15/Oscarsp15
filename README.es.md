<h1 align="center">Oscar Sirlopu</h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=18&duration=2800&pause=1000&color=8B949E&center=true&vCenter=true&width=560&lines=Data+%26+AI+Engineer;Backend+en+Python+y+TypeScript;Servidores+MCP+para+que+la+IA+trabaje+con+datos" alt="Data & AI Engineer" />
</p>

<p align="center">Airflow · IBM Netezza · AWS · FastAPI · Node.js · MCP / agentes LLM</p>

<p align="center">
  <a href="https://www.linkedin.com/in/oscar-sp/">LinkedIn</a> ·
  <a href="mailto:oscar.sirlopu@gmail.com">Email</a> ·
  Lima, Perú<br>
  <a href="README.md">English</a> · <b>Español</b>
</p>

Construyo pipelines de datos y el software que permite que la IA los opere con seguridad: APIs, servicios y servidores MCP con **permisos y garantías verificables**, no con buena fe.

<table>
<tr>
<td valign="top" width="33%">

**Data Engineering**
- DAGs en Airflow, ETL/ELT
- Netezza on-prem y SaaS
- Validación de datos y auditorías de drift

</td>
<td valign="top" width="33%">

**AI Engineering**
- Servidores MCP para agentes LLM
- Tool calling con perfiles de permisos
- Búsqueda semántica sobre código SQL

</td>
<td valign="top" width="33%">

**Backend**
- APIs REST (FastAPI, Node.js)
- Workers y recolectores en segundo plano
- Integraciones con APIs externas y webhooks

</td>
</tr>
</table>

### Destacados

- **IA con barreras.** [nz-mcp](https://github.com/Oscarsp15/nz-mcp) permite que asistentes de IA consulten y mantengan IBM Netezza detrás de tres barreras: tools de un solo propósito, un guard de SQL y los grants de la base. Publicado en PyPI.
- **Seguridad comprobable en una CLI.** [outlook-cli](https://github.com/Oscarsp15/outlook-cli) lee correo y deja borradores; tests sobre el árbol sintáctico demuestran que nunca puede enviar.
- **Observabilidad sin carga.** [nz-monitor](https://github.com/Oscarsp15/nz-monitor) sigue skew, espacio y sesiones a partir de snapshots, sin estresar la base que vigila.

### Proyectos

| Proyecto | Qué hace | Por qué es interesante |
|---|---|---|
| [**nz-mcp**](https://github.com/Oscarsp15/nz-mcp) | Servidor MCP para IBM Netezza, en PyPI | Perfiles de permisos (read / write / admin), un ADR por cada decisión |
| [**outlook-cli**](https://github.com/Oscarsp15/outlook-cli) | Outlook desde la terminal | "Nunca envía" está demostrado con tests sobre el árbol sintáctico, no prometido |
| [**nz-monitor**](https://github.com/Oscarsp15/nz-monitor) | Observabilidad para Netezza: skew, espacio, sesiones | FastAPI + recolector de snapshots: vigila la base sin cargarla |
| [**nz-workbench**](https://github.com/Oscarsp15/nz-workbench) | Mantenimiento de procedimientos asistido por IA | Búsqueda semántica local y clonado PROD→DESA con ediciones quirúrgicas |
| [**arqyx-mcp**](https://github.com/Oscarsp15/arqyx-mcp) | Diseño de ERD y arquitecturas en un lienzo en vivo | Experimento: MCP + WebSocket + React Flow |

También construí (privado): un catálogo web con backend en Node.js, un worker de procesamiento y un reproductor HLS que funciona en Smart TV antiguos.

### Cómo trabajo

- **Garantías que se pueden comprobar.** Si una herramienta nunca debe hacer algo, un test lo demuestra.
- **No cargar lo que se vigila.** Los recolectores leen snapshots; las consultas en vivo son explícitas.
- **Las decisiones quedan escritas.** ADRs, contratos de tools y límites declarados, incluido lo que no se detecta.

### Stack

<img src="https://skillicons.dev/icons?i=python,ts,nodejs,fastapi,postgres,aws,terraform,docker,linux,githubactions" height="36" />

SQL · IBM Netezza · Apache Airflow · MCP · Claude · S3 · Lambda · SAM · Cognito

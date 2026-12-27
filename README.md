# 🤖 OpenCode: agente de IA para Windows

![OpenCode](opencode-ia.svg)

Guía de instalación y configuración de OpenCode como alternativa complementaria a Codex, utilizando modelos de inteligencia artificial gratuitos en la nube.

## 1. ¿Qué es OpenCode?

[OpenCode](https://opencode.ai/) es un agente de programación de código abierto que permite trabajar con proyectos locales, crear y modificar archivos, ejecutar comandos y utilizar diferentes proveedores de inteligencia artificial.

## 2. Arquitectura y funcionamiento

```mermaid
flowchart TD
    U[Usuario] --> A[OpenCode Desktop · Windows 10]
    A <--> F[Archivos y proyectos locales]
    A <--> T[PowerShell · Git · herramientas de vídeo]
    A <-->|Internet / API| Z[Proveedor OpenCode]
    A -. Conexión opcional .-> R[OpenRouter]
    Z <--> M[Modelos de IA remotos]
    R <--> N[Otros modelos compatibles]
```

El agente se ejecuta en el ordenador, mientras que los modelos de IA seleccionados se ejecutan en servidores remotos. OpenCode envía peticiones al modelo, recibe respuestas y utiliza sus herramientas locales para realizar las tareas autorizadas.

## 3. Instalación en Windows 10

Entorno utilizado: **Windows 10 22H2** con VirtualBox ya instalado.

1. Acceder a [opencode.ai/download](https://opencode.ai/download).
2. Seleccionar **Desktop → Download for Windows**.
3. Descargar el instalador correspondiente a la arquitectura del equipo (x64 en un equipo compatible de 64 bits).
4. Ejecutar el instalador y abrir OpenCode.
5. Abrir una carpeta de proyecto de pruebas.

No ha sido necesario instalar WSL, Docker, Ollama ni DeepSeek Harness, ni modificar Hyper-V o VirtualBox.

## 4. Configuración de los modelos gratuitos

En el selector de modelos de OpenCode, elegir un modelo marcado como **Gratis**. Durante la prueba estaban disponibles, entre otros:

| Modelo | Proveedor de acceso |
| --- | --- |
| Big Pickle | OpenCode |
| DeepSeek V4.1 Flash 1214 | OpenCode |
| Nemotron 3.5 Super VL | OpenCode |
| MiMo-V2.6-Flash | OpenCode |

Se comprobó inicialmente la respuesta de Big Pickle y después se seleccionó DeepSeek para crear una página web. La disponibilidad y las cuotas de los modelos gratuitos pueden cambiar.

## 5. OpenRouter (opcional)

[OpenRouter](https://openrouter.ai/) es un intermediario que proporciona acceso a distintos modelos mediante una API. No es necesario para utilizar los modelos gratuitos incluidos en OpenCode.

La cuenta se creó seleccionando **Individual**, se generó una clave API y se omitió el método de pago. La conexión con OpenCode quedó pendiente, al no ser necesaria para la primera prueba.

Para conectarlo posteriormente, seleccionar OpenRouter en los proveedores de OpenCode, introducir la clave API de forma privada y elegir un modelo gratuito compatible. No añadir saldo ni activar recargas automáticas si se desea evitar gastos.

## 6. Primera prueba realizada

Con DeepSeek seleccionado y el modo Build, se solicitó:

> Crea una página web HTML con un diseño moderno y futurista sobre ASIR. Incluye los estilos CSS en el propio archivo HTML. Guarda el resultado como index.html en el proyecto actual, sin sobrescribir ningún archivo existente.

**Resultado:** creación de la página web confirmada por el usuario.

## 7. Aplicaciones y siguientes pruebas

- [x] Instalación de OpenCode Desktop.
- [x] Uso de modelos gratuitos.
- [x] Creación de una página web local.
- [ ] Gestión de repositorios GitHub mediante Git.
- [ ] Creación de vídeos mediante herramientas como FFmpeg o Remotion.
- [ ] Conexión opcional con OpenRouter.

## 8. Seguridad y buenas prácticas

- Trabajar inicialmente en carpetas de pruebas y revisar los cambios antes de publicarlos.
- No subir claves API, contraseñas ni datos personales de alumnos a GitHub.
- Recordar que los modelos remotos pueden recibir fragmentos de archivos y peticiones.
- Revisar permisos y comandos del agente; confirmar las operaciones destructivas.
- Utilizar únicamente modelos gratuitos si no se desea asumir costes adicionales.

## 9. Enlaces de interés

- [OpenCode — web oficial](https://opencode.ai/)
- [Documentación de OpenCode](https://opencode.ai/docs/)
- [Repositorio oficial de OpenCode](https://github.com/anomalyco/opencode)
- [Modelos gratuitos de OpenRouter](https://openrouter.ai/collections/free-models)

---

**Objetivo:** disponer de un agente complementario a Codex sin aumentar el gasto mensual, sujeto a las cuotas y disponibilidad de los modelos gratuitos.

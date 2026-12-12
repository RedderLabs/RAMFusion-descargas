# RAMFusion Monitor — descargas

Instaladores de la **versión de prueba** de RAMFusion Monitor para Windows. El código del proyecto
no está en este repositorio; aquí solo hay las versiones publicadas y el formulario de informes.

## Qué es

Una app que **solo mide**: muestra en vivo la RAM, la VRAM, los discos, la CPU, la GPU y la red de tu
equipo. No cambia nada del sistema, no promete mejoras de rendimiento y no se conecta a internet.

**No usa ningún disco como memoria.** El disco donde está instalado Windows (normalmente C:) nunca se
usará para ello, tampoco en versiones futuras.

## Descargar e instalar

1. Descarga la [última versión](https://github.com/RedderLabs/RAMFusion-descargas/releases/latest/download/RAMFusion-Monitor-setup.exe)
   (`RAMFusion-Monitor-setup.exe`). Las anteriores están en [todas las versiones](https://github.com/RedderLabs/RAMFusion-descargas/releases).
2. (Opcional) Comprueba que el archivo es el publicado: en PowerShell,
   `Get-FileHash .\RAMFusion-Monitor-setup.exe -Algorithm SHA256` debe dar la huella que aparece en las notas de la versión.
3. Ejecútalo. Se instala solo para tu usuario y **no pide permisos de administrador**.
4. El instalador aún no está firmado con un certificado de editor, así que Windows SmartScreen puede
   mostrar «Windows protegió su PC». Pulsa **Más información** y después **Ejecutar de todas formas**.

Requisitos: Windows 10 u 11 de 64 bits. Se desinstala desde *Configuración → Aplicaciones*.

## Enviar un informe

Nos ayuda mucho saber cómo funciona en equipos distintos del nuestro, sobre todo si algo no se mide
bien o falla. Es voluntario.

1. En la app, ve a **Ajustes → Crear informe de diagnóstico**. Mide tu equipo durante 2 minutos.
2. Revisa el informe completo en pantalla y pulsa **Guardar…**.
3. Envíalo de una de estas dos formas:
   - **Con cuenta de GitHub:** pulsa **Enviar con GitHub** (o abre
     [el formulario de informes](https://github.com/RedderLabs/RAMFusion-descargas/issues/new?template=informe.yml))
     y adjunta el archivo. **Lo que envíes en el formulario es público.**
   - **Sin cuenta, o si prefieres que no sea público:** pulsa **Enviar por correo** o escribe a
     **contacto@redderlabs.com** y adjunta el archivo.

### Qué contiene el informe

La versión de la app; Windows (producto y compilación); los modelos y capacidades de CPU, RAM, GPU,
discos y pantallas; el estado de cada sensor; mínimo, media y máximo de cada medida durante los
2 minutos; y los fallos de la app de los últimos 7 días.

**No contiene** tu nombre de usuario, el nombre del equipo, números de serie, programas abiertos,
rutas de tus archivos ni los nombres que pusiste a tus unidades.

# Sílabo de Linux · Conquer Blocks

Al finalizar, el alumnado podrá trabajar desde una terminal Linux, organizar archivos, gestionar el acceso de un equipo y explicar dos situaciones habituales en Linux: cómo se inicia una tarea a una hora prevista y dónde se ejecutan las órdenes durante una conexión por SSH.

**17 clases · 45 minutos por clase · 12 h 45 min en total.** Cada presentación admite un máximo de **10 diapositivas**, incluidas portada y cierre.

## Cómo transcurre una clase

| Minutos | Qué ocurre en el aula |
| --- | --- |
| 0–5 | Recuperar un resultado de la sesión anterior y plantear la tarea del día. En la primera clase, partir de una experiencia del alumnado. |
| 5–15 | Explicar los conceptos necesarios y ilustrarlos con un ejemplo o una demostración. En las sesiones de ejercicios, resolver el primer paso con el grupo. |
| 15–30 | Trabajar el caso indicado en el programa. En las clases de cron y SSH, comentar el ejemplo y pedir al grupo que explique qué ocurriría si cambia un detalle. |
| 30–45 | **Preguntas y consultas.** Retomar el concepto o el paso que generó dudas y aclararlo con otro ejemplo. |

## Recorrido del curso

| Clases | Bloque | Qué se lleva el alumnado |
| --- | --- | --- |
| 1–3 | Entorno de trabajo | Una terminal Linux lista para las prácticas, en Ubuntu virtualizado o en WSL. |
| 4–8 | Comandos, archivos y rutas | Un árbol de proyecto que sabe recorrer y reorganizar. |
| 9–10 | Procesamiento de archivos | Un informe obtenido desde la terminal y una copia comprimida del proyecto. |
| 11–14 | Administración de accesos | Una carpeta de equipo con permisos comprobados desde cuentas distintas. |
| 15–17 | Automatización, acceso remoto y repaso | Una explicación de cómo funcionan las tareas programadas y las sesiones remotas, y una guía personal de consulta. |

## Programa clase a clase

La última columna describe una comprobación que se hace **dentro de los 30 minutos de clase**. Los temas de referencia sirven para preparar ejemplos o ampliar las notas del ponente.

### Bloque 1 · Entorno de trabajo

| Clase | Qué se trabaja | Práctica y resultado |
| --- | --- | --- |
| 1 · Qué es Linux y qué es una terminal | Situar Unix, GNU y Linux en una breve línea temporal. Distinguir kernel, distribución, entorno gráfico, terminal y shell. Relacionar Ubuntu con el software libre y sus licencias. | Abrir una terminal en la demostración e identificar qué componente recibe la orden, cuál la interpreta y qué papel cumple el kernel. |
| 2 · Instalar Ubuntu en VirtualBox | Partir de una ISO ya descargada. Mostrar la interfaz de VirtualBox, crear la máquina con RAM y disco VDI y recorrer el instalador de Ubuntu. Identificar partición raíz, punto de montaje, swap y usuario. | Pasar a una máquina ya instalada mientras termina la instalación de ejemplo. Iniciar sesión, abrir la terminal y comprobar el ajuste de resolución o el portapapeles con Guest Additions. Cerrar con las alternativas originales: VMPal en Mac con Apple Silicon, VMware en escritorio y Try Omarchy o unkernel en el navegador. |
| 3 · Preparar una terminal Linux en Windows | Presentar WSL como otra vía para las mismas prácticas. Mostrar `wsl --install`, la creación del usuario y la selección del perfil Ubuntu en Windows Terminal. Explicar cómo comprobar la virtualización para WSL 2 y cuándo aparece el modo de desarrollador en guías antiguas. Tener una instancia lista para la demostración. | En Ubuntu, instalar fish, añadir Fisher y configurar el prompt con Tide. Abrir una carpeta desde WSL en VS Code con `code .` y comprobar que el editor está conectado a WSL. Quien use la máquina virtual seguirá el resto del curso desde su terminal de Ubuntu. |

**Referencia para la clase 3.** Dedicar los primeros 15 minutos al entorno, el primer inicio y el diagnóstico de WSL (virtualización en BIOS/UEFI y Plataforma de máquina virtual). Del minuto 15 al 30, demostrar fish → Fisher → Tide y comprobar la conexión con VS Code. Usar `fish --version` para elegir la versión de Tide, `fisher list` para verificar los complementos y `tide configure` para volver al asistente. Reservar los últimos 15 minutos para consultas.

### Bloque 2 · Comandos, archivos y rutas

| Clase | Qué se trabaja | Práctica y resultado |
| --- | --- | --- |
| 4 · Leer y ejecutar un comando | Reconocer el prompt, los indicadores habituales `$` y `#`, el uso de mayúsculas y la sintaxis de opciones y argumentos. Consultar `man` y `--help`. Ubicar `/home`, `/etc`, `/bin`, `/var` y `/tmp` en el árbol. | Identificar usuario y sistema con `whoami` y `uname`. Buscar una opción en la ayuda y repetir la orden usando historial y tabulador. |
| 5 · Archivos, enlaces y configuración | Distinguir nombre, inodo y contenido. Reconocer archivos ocultos, enlaces duros y simbólicos. Localizar la configuración del sistema en `/etc` y reconocer un script de shell. | Comparar un archivo de ejemplo y sus dos enlaces con `ls -li`. Predecir qué se podrá leer tras renombrar el original y verificarlo. |
| 6 · Directorios, rutas y patrones | Recorrer con `cd` un árbol de ejemplo usando `.`, `..`, `~` y rutas absolutas y relativas. Distinguir los comodines `*`, `?`, `[abc]` y `[!abc]` de la expansión de llaves `{a,b}`. | Llegar al mismo directorio por dos rutas. Predecir qué nombres coincidirán con un patrón y contrastarlos con la salida de `ls`. |
| 7 · Crear y reorganizar un proyecto | Usar `pwd`, `ls -la`, `mkdir`, `cp` y `mv`. Comparar `rmdir`, `rm` y `rm -r` en una carpeta de práctica. | Crear dos carpetas, copiar un archivo, renombrar la copia y borrar solo la carpeta de ensayo tras comprobar su ruta y contenido. |
| 8 · Taller de archivos y directorios | Combinar las clases 4–7 para ordenar una carpeta de entregas. Dar al grupo el árbol inicial y el resultado esperado. | Crear destinos, seleccionar archivos por patrón, moverlos y limpiar duplicados. Contrastar el árbol obtenido con el esperado durante la resolución en directo. |

**Referencia para las clases 4 y 5.** Sistemas de archivos ext4, NTFS y FAT. Comandos breves de consulta y sesión como `date`, `cal`, `who`, `clear`, `whereis`, `passwd`, `history` y `exit`. Ejemplos de configuración en `/etc/fstab`, `/etc/hostname`, `/etc/hosts` y las fuentes de APT. Retomar `/etc/passwd`, `/etc/group` y `/etc/shadow` en la clase 11.

### Bloque 3 · Procesamiento de archivos

| Clase | Qué se trabaja | Práctica y resultado |
| --- | --- | --- |
| 9 · Buscar, leer y combinar resultados | Trabajar sobre el proyecto de la clase 8. Crear y editar texto con `touch` y `nano`, leerlo con `cat`, `head` y `tail`, buscar con `find` y contar con `wc`. Mostrar cómo una tubería conecta dos comandos y cómo una redirección guarda su salida. | Localizar los archivos de texto, contar las coincidencias y guardar la lista en un informe. Mostrar cómo incluir los archivos del proyecto en un archivo comprimido con `tar`. |
| 10 · Taller de búsqueda y copias | Recuperar la búsqueda y el informe de la clase 9. Separar los resultados de los mensajes de error y practicar el empaquetado y la extracción. | Editar un archivo de muestra, regenerar el informe con una tubería o redirección y comprimir el proyecto. Extraer la copia en otra carpeta y comprobar que contiene el archivo editado. |

**Referencia para el bloque.** Consultar tipo y contenido con `file` y `more`, uso de disco con `du` y `df`, búsquedas con `locate` y compresión con `zip`. Comparar `>`, `>>`, `<` y `2>` sobre el informe. Mostrar en las notas un ejemplo de encadenamiento y otro de ejecución en segundo plano.

### Bloque 4 · Administración de accesos

| Clase | Qué se trabaja | Práctica y resultado |
| --- | --- | --- |
| 11 · Usuarios y grupos | Distinguir root, cuentas de sistema y cuentas normales mediante UID y GID. Interpretar `/etc/passwd` y `/etc/group`, y explicar qué protege `/etc/shadow`. Introducir `sudo`, `su` y los grupos primario y secundarios. | Crear una cuenta y un grupo de práctica con `adduser` y `addgroup`. Añadir la cuenta al grupo con `usermod` y verificar su identidad y pertenencia con `id` y `groups`. |
| 12 · Taller de cuentas de equipo | Consultar registros con `more`, `cut` y `wc`. Practicar la asignación de grupos primarios y secundarios, el cambio de datos de una cuenta y la redirección de errores con `2>`. | Preparar dos cuentas de prueba para el proyecto. Comprobar sus grupos y ensayar `deluser` y `delgroup` con una cuenta y un grupo temporales. Conservar las dos cuentas del equipo. |
| 13 · Interpretar y cambiar permisos | Leer propietario, grupo y permisos en `ls -l`. Distinguir lectura, escritura y ejecución en archivos y directorios. Aplicar `chmod` simbólico y octal, `chown` y `chgrp`. | Obtener permisos `644` en un archivo y `755` en un directorio. Quitar al usuario de prueba el permiso de atravesar el directorio, comprobar el efecto y restaurarlo. |
| 14 · Taller de carpeta compartida | Integrar las cuentas de la clase 12 y los permisos de la 13. Acordar quién puede entrar, leer y escribir. Observar cómo `umask` afecta a los archivos nuevos. | Crear una carpeta de equipo y una privada. Cambiar de cuenta con `su`, probar los accesos previstos y contrastar los resultados con lo acordado. |

**Referencia para el bloque.** Cambio de contraseña con `passwd`, modificación de grupos con `groupmod` y función del grupo `sudo` en Ubuntu. Para profundizar en permisos, comparar copias y enlaces, el alcance de `-R` y el uso de `chmod --reference`.

### Bloque 5 · Automatización, acceso remoto y repaso

| Clase | Qué se trabaja | Cómo comprobar la comprensión |
| --- | --- | --- |
| 15 · ¿Quién inicia la copia de las ocho? | Recordar la copia de la clase 10. Imaginar que debe repetirse cada día a las ocho en un equipo que permanece encendido. El programa de copia sabe qué archivos guardar. Cron consulta el horario e inicia ese programa cuando corresponde. A esa tarea programada se la llama *cron job*. | Plantear un cambio: «Ahora queremos la misma copia los viernes a las seis». Pedir al grupo que identifique qué cambia, qué se conserva y quién inicia la copia si la persona ya cerró su terminal. |
| 16 · ¿En qué equipo se ejecuta mi orden? | Dibujar un portátil y el servidor de la academia. SSH permite abrir una sesión en el servidor mediante una conexión cifrada. Seguir el recorrido de una orden conocida: la persona escribe `ls` en el portátil, el servidor lista su carpeta y el resultado aparece en la pantalla del portátil. | Imaginar que solo el servidor contiene el archivo `entregas.txt`. ¿En qué listado aparecería: antes de conectarse, durante la sesión o después de volver a la terminal local? Pedir al grupo que explique qué equipo produce cada listado. |
| 17 · Clínica de dudas y cierre | Dedicar los 30 minutos lectivos a reconstruir los ejercicios que más costaron. Elegir casos del curso, como una ruta incorrecta, un acceso denegado o una copia que no aparece. | Resolver los casos en directo y anotar en una chuleta el síntoma, el comando de comprobación y la corrección. Reservar los últimos 15 minutos para consultas abiertas del alumnado. |

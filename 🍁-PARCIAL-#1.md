## ♦️DESCRIPCIÓN GENEREAL 🗺️🥇
Como parte de un proyecto académico, esta sección tiene como objetivo ampliar, explicar y detallar los conceptos abordados en clase para garantizar una completa comprensión y registro de cada sesión. Además, servirá como plataforma para la entrega de algunas de las tareas asignadas durante el curso. La intención es organizar toda la información en períodos de dos clases (semanalmente) para facilitar la gestión y comprensión de los contenidos. 

![image](https://github.com/CarlosDanielQuePerez/Sistemas-operativos-POSIX/assets/157556648/50da4cac-368e-4a29-8866-1bb9f98c3664)

## ♦️INTRODUCCIÓN A LOS SISTEMAS POSIX 🖥️ ☄️ 
17 & 19/01/2024.

Los sistemas POSIX, acrónimo de "Portable Operating System Interface" (Interfaz de Sistema Operativo Portátil), constituyen un conjunto de estándares desarrollados con el objetivo de promover la portabilidad entre sistemas operativos Unix. Estos estándares son definidos por el Instituto de Ingenieros Eléctricos y Electrónicos (IEEE) y la norma Open Group.

Los sistemas POSIX proporcionan una interfaz común para la programación y la ejecución de aplicaciones en entornos Unix, permitiendo que el código fuente escrito para un sistema POSIX pueda ejecutarse en otros sistemas compatibles. Esto ha contribuido significativamente a la interoperabilidad entre distintas variantes de sistemas operativos Unix, facilitando el desarrollo de software portátil y robusto.

Entre los componentes clave de los sistemas POSIX se encuentran las llamadas al sistema, las utilidades de línea de comandos y las interfaces de programación de aplicaciones (API). Estos elementos forman la base para el desarrollo de aplicaciones multiplataforma, lo que ha sido esencial para la evolución de la informática moderna y la conectividad entre sistemas heterogéneos.

## ♦️BASH 👾 🛡️ 
24 & 26/01/2024.

Bash es un acrónimo que se refiere a "Bourne Again SHell". Es un intérprete de comandos y un lenguaje de scripting utilizado principalmente en sistemas operativos Unix y sistemas tipo Unix, como Linux. Bash es una mejora del shell Bourne original (sh), que es el shell estándar en muchos sistemas Unix.

Como intérprete de comandos, Bash proporciona una interfaz entre el usuario y el sistema operativo, permitiendo al usuario ejecutar comandos, acceder a programas y gestionar archivos. Además de ser un intérprete de comandos, Bash también es un lenguaje de scripting, lo que significa que permite la creación de scripts (secuencias de comandos) para automatizar tareas o realizar operaciones más complejas mediante la combinación de varios comandos.

Bash es ampliamente utilizado en sistemas Unix y Linux debido a su versatilidad, potencia y compatibilidad con el shell Bourne original. Proporciona características como la expansión de comandos, la manipulación de variables, la redirección de entrada/salida, la ejecución condicional y bucles, lo que lo convierte en una herramienta poderosa para la administración del sistema y la automatización de tareas.

## ♦️SCRIPTS 🕵️ 📝
31/01 & 02/02/2024

Un script es un conjunto de instrucciones o comandos escritos en un lenguaje de scripting que se utiliza para realizar una tarea o conjunto de tareas específicas de manera automatizada. Los scripts son secuencias de comandos que pueden ser interpretadas o ejecutadas por un intérprete, en lugar de ser compiladas como programas tradicionales.

Los scripts son comúnmente utilizados para automatizar procesos en sistemas informáticos, realizar tareas repetitivas, manipular archivos, gestionar recursos del sistema, entre otras funciones. Los lenguajes de scripting, como Bash, Python, Perl, JavaScript, y muchos otros, son comúnmente utilizados para escribir scripts.

Un aspecto clave de los scripts es su capacidad para ser modificados fácilmente y ejecutados en entornos diversos. Al ser texto plano, los scripts pueden ser editados con un editor de texto y adaptados según las necesidades del usuario o del sistema en el que se están ejecutando.

## ♦️TAREA 993 18 scripts: 

> ### https://asciinema.org/a/kLwWALX9iEJpWtFqSK2I25w6J (01-17)
> ### https://asciinema.org/a/9x2LWzjUk5nA6as77U3EbCCHL (18)

## ♦️HISTORIA DE LOS SISTEMAS POSIX ⏳🕒
La historia de los sistemas POSIX se remonta a la década de 1980. POSIX es un conjunto de estándares desarrollados para garantizar la compatibilidad entre sistemas operativos UNIX y permitir la portabilidad de aplicaciones entre ellos. La necesidad de estándares surgió a medida que diferentes variantes de sistemas UNIX se desarrollaban y se volvían incompatibles entre sí.

Aquí hay un resumen de los hitos importantes en la historia de los sistemas POSIX:

1. **Orígenes en UNIX:** El desarrollo de UNIX comenzó en los laboratorios Bell de AT&T en la década de 1960. A medida que UNIX se extendió a otras instituciones y empresas, surgieron variantes incompatibles. La necesidad de estándares se hizo evidente.

2. **IEEE POSIX:** En 1988, el Instituto de Ingenieros Eléctricos y Electrónicos (IEEE) estableció el comité IEEE 1003 para desarrollar estándares para la interfaz de sistemas operativos. Este esfuerzo resultó en la creación de la familia de estándares POSIX.

3. **POSIX.1:** En 1990, se publicó el primer estándar POSIX, conocido como POSIX.1. Este estándar especifica la interfaz de línea de comandos y la interfaz de programación de aplicaciones (API) para los sistemas operativos compatibles con UNIX.

4. **POSIX.1b y POSIX.1c:** Estos estándares se desarrollaron para abordar áreas específicas como la extensión de servicios para procesos, señales, semáforos, entre otros. POSIX.1b se centró en extensiones para sistemas en tiempo real, mientras que POSIX.1c abordó las funciones de procesamiento de información.

5. **POSIX.2:** Publicado en 1993, este estándar amplió las funcionalidades de POSIX.1 y agregó la interfaz de línea de comandos extendida, incluyendo utilidades de shell y comandos adicionales.

6. **Adopción generalizada:** A medida que los sistemas operativos basados en UNIX, como Linux y FreeBSD, ganaron popularidad, la adopción de los estándares POSIX se volvió más generalizada. Los desarrolladores comenzaron a seguir las especificaciones de POSIX para garantizar la portabilidad de sus aplicaciones entre diferentes sistemas UNIX.

7. **Evolución continua:** A lo largo de los años, se han lanzado varias revisiones y extensiones de los estándares POSIX para abordar nuevas tecnologías y requisitos. Esto incluye extensiones para redes, sistemas distribuidos, y mejoras en áreas como la concurrencia y la seguridad.

## ♦️ COMANDOS "MÁGICOS" 🖱️⌨️ 
07 & 09/02/2024
> (Repaso)
* `` ls ``: Lista los archivos y directorios en el directorio actual.
* `` cd ``: Cambia el directorio actual.
* `` pwd ``: Muestra la ruta del directorio actual.
* `` mkdir ``: Crea un nuevo directorio.
* `` rm ``: Elimina archivos o directorios.
* `` cp ``: Copia archivos o directorios.
* `` mv ``: Mueve o renombra archivos o directorios.
* `` cat ``: Muestra el contenido de un archivo.
*  `` grep ``: Busca patrones en archivos.
* `` echo ``: Imprime texto en la pantalla.
* `` chmod ``: Cambia los permisos de archivos o directorios.
* `` chown ``: Cambia el propietario de archivos o directorios.
* `` sudo ``: Ejecuta un comando con privilegios de superusuario.
* `` ps ``: Muestra los procesos en ejecución.
* `` kill ``: Termina un proceso.
* `` ssh ``: Inicia una sesión segura en un servidor remoto.
* `` wget ``: Descarga archivos desde internet.
* `` tar ``: Crea o extrae archivos comprimidos.
* `` df ``: Muestra el espacio en disco disponible.
* `` history ``: Muestra el historial de comandos utilizados.

## ♦️ TUBERÍAS 🍄 🌟 
14 & 16/02/2024

Las tuberías, representadas por el símbolo `` | `` pipe son una característica poderosa que te permite combinar la salida de un comando con la entrada de otro. Esto significa que puedes tomar el resultado de un comando y pasarlo como entrada a otro comando, permitiendo así la creación de cadenas de comandos complejas y potentes.

``cat archivo.txt | grep "patrón" | sort | uniq`` 

Este comando lee el contenido del archivo archivo.txt, filtra las líneas que contienen el patrón especificado, luego ordena las líneas y finalmente elimina las líneas duplicadas.

♦️COMANDO HECHO EN CLASE: 

> ``grep -E "[7-9]|10" lista.txt | wc``





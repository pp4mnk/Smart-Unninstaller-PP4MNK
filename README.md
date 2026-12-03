# SmartUninstaller 3.0 – PP4MNK | The Smart Way to Uninstall Software in Puppy Linux

**Designed for F96CE_XFCE_FUSILLI**

![Version](https://img.shields.io/badge/version-3.0-blue) ![Platform](https://img.shields.io/badge/platform-Puppy%20Linux-blue) ![GUI](https://img.shields.io/badge/GUI-YAD%20%2F%20GTK-blue) ![Languages](https://img.shields.io/badge/languages-ES%20%2F%20EN-blue)

**[Español](#espanol) · [English](#english) · [Download / Descarga](#download)**

**[⬇ Descargar / Download — SourceForge](https://sourceforge.net/projects/smart-unninstaller-pp4mnk/) · [📖 Artículo oficial / Official blog post](https://puppyxfcefusilli.wordpress.com/2026/12/03/smart-unnistaller-pp4mnk-v2-3/)**

[![SourceForge](https://img.shields.io/badge/SourceForge-Download-orange?logo=sourceforge&logoColor=white)](https://sourceforge.net/projects/smart-unninstaller-pp4mnk/) [![WordPress](https://img.shields.io/badge/WordPress-Official%20Post-blue?logo=wordpress&logoColor=white)](https://puppyxfcefusilli.wordpress.com/2026/12/03/smart-unnistaller-pp4mnk-v2-3/)

## Índice / Table of contents

| Español | English |
| --- | --- |
| [Características](#features-es) | [Features](#features-en) |
| [Guía de uso](#usage-es) | [User guide](#usage-en) |
| [Tipos de instalación](#packages-es) | [Installation types](#packages-en) |
| [Seguridad](#safety-es) | [Safety](#safety-en) |
| [Instalación](#install-es) | [Installation](#install-en) |
| [Ayuda](#help-es) | [Help](#help-en) |
| [Información técnica](#technical-es) | [Technical information](#technical-en) |
| [Filosofía](#philosophy-es) | [Philosophy](#philosophy-en) |

---

<a id="espanol"></a>

## 🇪🇸 ESPAÑOL

### SmartUninstaller 3.0: desinstalar programas nunca había sido tan sencillo

Uno de los aspectos que pueden resultar más confusos para los usuarios de Puppy Linux es la desinstalación de aplicaciones. A diferencia de otras distribuciones Linux, Puppy permite instalar software mediante diferentes sistemas de paquetes y aplicaciones portables, cada uno con su propio procedimiento de eliminación.

Para facilitar esta tarea nace **SmartUninstaller – PP4MNK**, una utilidad gráfica diseñada especialmente para F96CE_XFCE_FUSILLI, cuyo objetivo es centralizar, simplificar y hacer más segura la desinstalación de software.

SmartUninstaller no pretende ser simplemente otro gestor de paquetes. Su finalidad es proporcionar al usuario información útil antes de eliminar una aplicación, ayudándole a comprender qué está desinstalando y cuáles podrían ser las consecuencias para su sistema operativo.

<a id="features-es"></a>

### Características principales

- Interfaz gráfica intuitiva y profesional con el estilo azul y blanco característico de PP4MNK.
- Detección de diferentes tipos de instalaciones.
- Clasificación de aplicaciones mediante filtros PET, DEB, PKG y Portable.
- Buscador de aplicaciones instaladas.
- Iconos individuales cuando están disponibles.
- Información sobre el programa seleccionado.
- Análisis de posibles consecuencias de la desinstalación.
- Consulta de archivos asociados a los paquetes.
- Comprobación de dependencias en paquetes DEB.
- Protección frente a la eliminación accidental de componentes críticos.
- Barra de progreso durante las operaciones compatibles.
- Historial de desinstalaciones.
- Acceso a los gestores nativos de Puppy Linux.
- Manual de usuario detallado en español e inglés.
- Funcionamiento sin necesidad de Tkinter.

<a id="usage-es"></a>

### ¿Cómo funciona?

El funcionamiento de SmartUninstaller está pensado para que cualquier usuario, independientemente de sus conocimientos de Linux, pueda utilizarlo fácilmente.

**1. Localiza el programa**

Al iniciar SmartUninstaller, puedes consultar las aplicaciones detectadas en tu sistema. Utiliza el buscador o los filtros disponibles para localizar rápidamente el programa que deseas eliminar.

**2. Selecciona la aplicación**

Selecciona el programa sobre el que deseas actuar y consulta la información disponible.

SmartUninstaller te ayudará a identificar:

- El tipo de instalación.
- El método recomendado de desinstalación.
- La finalidad del programa, cuando exista una descripción disponible.
- Los archivos asociados al paquete.
- Las posibles dependencias.
- Las precauciones que debes tomar.
- Las posibles consecuencias para XFCE_FUSILLI.

**3. Revisa las advertencias**

No todos los programas pueden eliminarse sin consecuencias. Algunas aplicaciones utilizan bibliotecas compartidas o componentes necesarios para el funcionamiento de otros programas.

SmartUninstaller ayuda a identificar estos riesgos antes de proceder.

**4. Desinstala el programa**

Utiliza el botón de desinstalación y sigue el procedimiento indicado. Cuando sea posible, SmartUninstaller realizará la operación directamente. En otros casos, facilitará el acceso al gestor o procedimiento nativo correspondiente.

**5. Comprueba el resultado**

Actualiza el listado de aplicaciones y consulta el historial de las operaciones registradas.

<a id="packages-es"></a>

### Diferentes tipos de instalaciones

**PET Packages**

Los paquetes PET son uno de los formatos tradicionales de Puppy Linux. Su eliminación debe respetar los registros del gestor de paquetes para evitar dejar archivos innecesarios o eliminar componentes compartidos.

**DEB Packages**

SmartUninstaller permite trabajar con paquetes Debian utilizando las herramientas disponibles en el sistema, realizando comprobaciones previas cuando corresponde.

Es importante distinguir entre eliminar un paquete y purgar también sus archivos de configuración registrados.

**PKG Packages**

Las instalaciones gestionadas mediante PKG requieren utilizar los procedimientos adecuados de este gestor, prestando especial atención a las dependencias.

**Portable Applications**

Las aplicaciones portables suelen contener todos sus archivos dentro de una carpeta independiente.

Antes de eliminar dicha carpeta, es recomendable comprobar si contiene perfiles personales, contraseñas, marcadores, configuraciones o documentos que deseamos conservar. También deben revisarse los accesos directos y las entradas del menú.

**SFS Modules**

Los módulos SFS deben descargarse mediante las herramientas correspondientes antes de eliminar sus archivos. SmartUninstaller facilita la identificación del procedimiento adecuado.

<a id="safety-es"></a>

### Seguridad ante todo

Eliminar software en Linux puede ser una operación sencilla, pero eliminar un componente equivocado puede provocar problemas importantes.

SmartUninstaller presta especial atención a componentes relacionados con:

- XFCE y Fusilli.
- Servidor gráfico Xorg.
- Bibliotecas GTK.
- Python.
- Bibliotecas compartidas.
- Kernel de Linux.
- Gestores de paquetes.
- Componentes esenciales del sistema.

Ningún sistema de comprobación puede garantizar que todas las desinstalaciones sean completamente seguras. Por ello, es recomendable realizar una copia de seguridad del savefile o savefolder antes de eliminar componentes importantes.

<a id="install-es"></a>

### Instalación y ejecución

SmartUninstaller se distribuye en formato PET para facilitar su instalación en Puppy Linux.

Una vez instalado, puede iniciarse desde el menú de aplicaciones o ejecutando el siguiente comando desde una terminal:

```bash
smartuninstaller-pp4mnk
```

<a id="help-es"></a>

### Ayuda integrada

El programa incluye documentación bilingüe en español e inglés, destinada tanto a usuarios principiantes como a usuarios experimentados.

La finalidad es que el usuario no solo pueda desinstalar aplicaciones, sino que también aprenda cómo funciona la gestión de software en Puppy Linux.

<a id="technical-es"></a>

### Información técnica para hackers, desarrolladores y usuarios avanzados

SmartUninstaller sigue una filosofía sencilla: aprovechar las herramientas existentes en Puppy Linux en lugar de sustituir innecesariamente sus mecanismos internos de gestión de paquetes.

La arquitectura desarrollada para SmartUninstaller utiliza Python 3 para la lógica del programa y YAD/GTK para la interfaz gráfica, evitando la dependencia de Tkinter.

**Tecnologías y herramientas relacionadas:**

- Python 3.
- YAD / GTK.
- Puppy Package Manager.
- APT.
- DPKG.
- PKG.
- Freedesktop Desktop Entries.
- Sistema de archivos por capas de Puppy Linux.

**Registros y directorios de interés:**

- `/root/.packages/`
- `/root/.packages/user-installed-packages`
- `/var/lib/dpkg/`
- `/usr/share/applications/`
- `/usr/share/pixmaps/`
- `/usr/share/icons/`
- `/usr/local/bin/`
- `/opt/`

Estos directorios permiten comprender cómo se registran las aplicaciones, cómo se almacenan sus archivos y cómo se integran en el escritorio.

**Comandos útiles para analizar paquetes:**

Consultar información de un paquete:

```bash
dpkg -s nombre-paquete
```

Consultar sus archivos instalados:

```bash
dpkg -L nombre-paquete
```

Identificar el paquete propietario de un archivo:

```bash
dpkg -S /ruta/al/archivo
```

Consultar dependencias inversas:

```bash
apt-cache rdepends --installed nombre-paquete
```

Simular una desinstalación:

```bash
apt-get -s remove nombre-paquete
```

Eliminar un paquete conservando sus archivos de configuración registrados:

```bash
dpkg -r nombre-paquete
```

Eliminar un paquete y purgar sus archivos de configuración registrados:

```bash
dpkg -P nombre-paquete
```

La simulación previa resulta especialmente importante porque permite detectar si una operación puede provocar la eliminación de otros paquetes.

También debe tenerse en cuenta la arquitectura por capas de Puppy Linux. Eliminar un archivo perteneciente a un SFS base de solo lectura puede ocultarlo mediante la capa de escritura, sin liberar realmente el espacio ocupado dentro del SFS original.

En instalaciones frugales, la persistencia de los cambios dependerá del PUPMODE y del sistema de guardado de sesión utilizado.

<a id="philosophy-es"></a>

### Filosofía del proyecto

SmartUninstaller nace con el objetivo de hacer Puppy Linux más accesible, práctico y sencillo, sin renunciar al control que caracteriza a esta distribución.

Los usuarios avanzados pueden estudiar el código, analizar los procedimientos empleados, proponer mejoras y adaptar la herramienta a sus propias necesidades.

**Menos complicaciones. Más información. Mayor control sobre tu sistema.**

---

<a id="english"></a>

## 🇬🇧 ENGLISH

### SmartUninstaller 3.0: uninstalling software has never been easier

One of the most confusing aspects of Puppy Linux for inexperienced users can be uninstalling applications. Unlike many other Linux distributions, Puppy supports several package formats and portable applications, each requiring its own removal procedure.

To simplify this task, I developed **SmartUninstaller – PP4MNK**, a graphical utility designed specifically for F96CE_XFCE_FUSILLI, aimed at centralizing, simplifying and improving the safety of software removal.

SmartUninstaller is not intended to be just another package manager. Its purpose is to provide useful information before removing an application, helping users understand what they are uninstalling and how the operation might affect their operating system.

<a id="features-en"></a>

### Main features

- Professional and intuitive graphical interface featuring the distinctive PP4MNK blue-and-white style.
- Detection of different software installation types.
- PET, DEB, PKG and Portable application filters.
- Installed application search.
- Individual application icons when available.
- Information about the selected application.
- Potential uninstall impact analysis.
- Package file information.
- Dependency checks for DEB packages.
- Protection against accidental removal of critical system components.
- Progress indicator during supported operations.
- Uninstallation history.
- Access to native Puppy Linux package management tools.
- Detailed bilingual English and Spanish documentation.
- No Tkinter dependency.

<a id="usage-en"></a>

### How does it work?

SmartUninstaller has been designed to be accessible to everyone, regardless of their Linux experience.

**1. Find the application**

Launch SmartUninstaller and browse the applications detected on your system. Use the search function or available filters to quickly locate the software you want to remove.

**2. Select the application**

Select the application and review the available information.

SmartUninstaller helps you identify:

- The installation type.
- The recommended uninstall method.
- The purpose of the application, when a description is available.
- Associated package files.
- Potential dependencies.
- Important precautions.
- Possible consequences for XFCE_FUSILLI.

**3. Review the warnings**

Not every application can be safely removed without consequences. Some applications use shared libraries or components required by other software.

SmartUninstaller helps identify these risks before proceeding.

**4. Uninstall the application**

Click the uninstall button and follow the recommended procedure. Whenever possible, SmartUninstaller performs the operation directly. Otherwise, it provides access to the appropriate native management tool or removal procedure.

**5. Check the result**

Refresh the application list and review the recorded operations in the uninstall history.

<a id="packages-en"></a>

### Supported installation types

**PET Packages**

PET packages are one of Puppy Linux's traditional software packaging formats. Their removal should respect the native package management records to avoid leaving unnecessary files or accidentally removing shared components.

**DEB Packages**

SmartUninstaller works with Debian packages using the tools available on the system, performing preliminary checks where appropriate.

Users should understand the difference between removing a package and purging its registered configuration files.

**PKG Packages**

Software managed through PKG requires the appropriate package management procedures, with particular attention to dependencies.

**Portable Applications**

Portable applications generally contain their files within an independent directory.

Before deleting that directory, users should check whether it contains personal profiles, passwords, bookmarks, configuration files or documents they wish to preserve. Desktop shortcuts and menu entries should also be reviewed.

**SFS Modules**

SFS modules should be unloaded using the appropriate tools before deleting their files. SmartUninstaller helps users identify the correct procedure.

<a id="safety-en"></a>

### Safety first

Removing software in Linux can be straightforward, but removing the wrong component may cause serious problems.

SmartUninstaller pays particular attention to components associated with:

- XFCE and Fusilli.
- Xorg display server.
- GTK libraries.
- Python.
- Shared libraries.
- Linux kernel.
- Package management tools.
- Essential system components.

No checking mechanism can guarantee that every uninstall operation is completely safe. Therefore, backing up your savefile or savefolder before removing important components is strongly recommended.

<a id="install-en"></a>

### Installation and execution

SmartUninstaller is distributed as a PET package for easy installation in Puppy Linux.

Once installed, launch it from the applications menu or execute the following command in a terminal:

```bash
smartuninstaller-pp4mnk
```

<a id="help-en"></a>

### Integrated help

The application includes bilingual English and Spanish documentation designed for both beginners and experienced users.

The goal is not only to help users uninstall software but also to help them understand how software management works in Puppy Linux.

<a id="technical-en"></a>

### Technical information for hackers, developers and advanced users

SmartUninstaller follows a straightforward philosophy: use the tools already available in Puppy Linux rather than unnecessarily replacing its internal package management mechanisms.

The architecture developed for SmartUninstaller uses Python 3 for application logic and YAD/GTK for the graphical interface, eliminating the Tkinter dependency.

**Related technologies and tools:**

- Python 3.
- YAD / GTK.
- Puppy Package Manager.
- APT.
- DPKG.
- PKG.
- Freedesktop Desktop Entries.
- Puppy Linux layered filesystem.

**Relevant system directories and package records:**

- `/root/.packages/`
- `/root/.packages/user-installed-packages`
- `/var/lib/dpkg/`
- `/usr/share/applications/`
- `/usr/share/pixmaps/`
- `/usr/share/icons/`
- `/usr/local/bin/`
- `/opt/`

These locations help developers understand how applications are registered, where their files are stored and how they integrate with the desktop environment.

**Useful package analysis commands:**

Display package information:

```bash
dpkg -s package-name
```

List installed package files:

```bash
dpkg -L package-name
```

Identify which package owns a file:

```bash
dpkg -S /path/to/file
```

Check installed reverse dependencies:

```bash
apt-cache rdepends --installed package-name
```

Simulate package removal:

```bash
apt-get -s remove package-name
```

Remove a package while retaining its registered configuration files:

```bash
dpkg -r package-name
```

Remove a package and purge its registered configuration files:

```bash
dpkg -P package-name
```

Pre-removal simulation is particularly important because it helps identify whether additional packages may be removed during an operation.

Developers should also consider Puppy Linux's layered filesystem architecture. Removing a file belonging to a read-only base SFS may simply hide it through the writable layer rather than reclaiming the space occupied inside the original SFS.

On frugal installations, changes are persisted according to the active PUPMODE and session-saving configuration.

<a id="philosophy-en"></a>

### Project philosophy

SmartUninstaller was created to make Puppy Linux more accessible, practical and user-friendly without sacrificing the freedom and control that make this distribution unique.

Advanced users are encouraged to study the source code, examine the underlying procedures, suggest improvements and adapt the application to their own requirements.

**Less complexity. More information. Greater control over your system.**

---

<a id="download"></a>

## DOWNLOAD / DESCARGA

**SmartUninstaller 3.0 – PP4MNK**

- Target distribution: F96CE_XFCE_FUSILLI.
- Package format: PET.
- Architecture: 64-bit target environment.
- Languages: English and Spanish.
- Developer: PP4MNK.

**Download, test, enjoy and share your feedback!**

**Developed by PP4MNK – Linux freedom, simplicity and innovation.**

https://puppyxfcefusilli.wordpress.com/


---

## Enlaces oficiales / Official links

**[⬇ Descargar / Download — SourceForge](https://sourceforge.net/projects/smart-unninstaller-pp4mnk/) · [📖 Artículo oficial / Official blog post](https://puppyxfcefusilli.wordpress.com/2026/12/03/smart-unnistaller-pp4mnk-v2-3/)**

[![SourceForge](https://img.shields.io/badge/SourceForge-Download-orange?logo=sourceforge&logoColor=white)](https://sourceforge.net/projects/smart-unninstaller-pp4mnk/) [![WordPress](https://img.shields.io/badge/WordPress-Official%20Post-blue?logo=wordpress&logoColor=white)](https://puppyxfcefusilli.wordpress.com/2026/12/03/smart-unnistaller-pp4mnk-v2-3/)

**[Blog PP4MNK / PP4MNK website](https://puppyxfcefusilli.wordpress.com/)**

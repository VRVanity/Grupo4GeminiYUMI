# Manual técnico: instalación dual-boot de Windows 10 y Ubuntu 24.04LTS con YUMI

## Ficha del documento

| Campo | Valor |
| --- | --- |
| **Versión de la actividad** | V1_Contenido_generado_por_IA |
| **Estado** | Borrador generado por IA; pendiente de revisión y prueba. |
| **Equipo responsable** | Grupo 4 |
| **Integrantes** | Alejandro, Minyar, Sara, Alexis |
| **Modelo de IA y versión** | Gemini 4 Neon |
| **Fecha de generación** | 17/12/2026 |
| **Sistema existente** | Windows 10; edición y compilación pendientes. |
| **Sistema que se instalará** | Ubuntu 24.04 LTS |
| **Herramienta USB** | YUMI exFAT 1.0.4.4 |
| **Equipo del taller** | EQ_04 |
| **Disco interno** | 250 GB; espacio disponible pendiente de comprobar. |

---

## 1. Propósito y alcance

Este manual técnico está dirigido a alumnos de 1.º de Desarrollo de Aplicaciones Multiplataforma (DAM). Su objetivo principal es guiar paso a paso en el proceso de instalación de **Ubuntu 24.04 LTS** en un ordenador del taller que ya cuenta con **Windows 10**, configurando un sistema de arranque dual (*dual-boot*) en el mismo disco interno de 250 GB.

### Objetivos y conceptos clave

* **Conservar Windows:** Se mantendrán intactos el sistema operativo Windows 10, sus aplicaciones instaladas y todos los archivos de usuario. No se utilizará la opción de borrado completo ni se reinstalará Windows.
* **¿Qué es un dual-boot?:** Es una configuración que permite instalar dos o más sistemas operativos independientes en el mismo disco duro de un ordenador. Al encender el equipo, aparecerá un gestor de arranque (en este caso, *GRUB*) que permitirá elegir visualmente si deseamos iniciar Ubuntu o Windows.
* **Prueba desde el USB frente a instalación:** El pendrive preparado con YUMI permite ejecutar una sesión en vivo (*Live USB*) de Ubuntu directamente desde la memoria RAM del equipo, sin modificar el disco duro. Esto sirve para comprobar el funcionamiento del hardware antes de tocar el almacenamiento interno. La instalación propiamente dicha es el proceso que copia los archivos del sistema operativo al disco interno de 250 GB.
* **Roles de las herramientas:**
* **YUMI exFAT:** Es la utilidad encargada de preparar el medio externo (pendrive) para que sea arrancable y almacene la imagen de Ubuntu.
* **Instalador de Ubuntu:** Es el software integrado en la distribución que gestiona el redimensionado del disco y la copia de los ficheros del sistema.


* **Método de instalación:** El procedimiento se basará exclusivamente en la **opción de instalación guiada** («Instalar Ubuntu junto a Windows Boot Manager»), evitando en todo momento el particionado manual avanzado para reducir el margen de error.

---

## 2. Material y requisitos previos

### Tabla de materiales

| Elemento | Descripción / Requisito | Estado |
| --- | --- | --- |
| **Ordenador del taller** | Equipo EQ_04 con disco interno de 250 GB y Windows 10 funcional. | Pendiente de verificar |
| **Pendrive USB** | Memoria USB (recomendado 16 GB o superior) libre de datos importantes. | Pendiente de preparar |
| **YUMI exFAT** | Versión oficial 1.0.4.4 descargada. | Pendiente de verificar |
| **Imagen ISO** | Ubuntu 24.04 LTS descargada desde su sitio oficial. | Pendiente de verificar |
| **Conexión a Internet** | Red del taller para actualizaciones y descarga de paquetes durante la instalación. | Pendiente de verificar |
| **Medio de copia de seguridad** | Disco externo o almacenamiento en nube para respaldar archivos críticos. | Obligatorio antes de iniciar |

### Comprobaciones previas en el equipo

1. **Identificación del disco interno y pendrive:**
* El disco interno se identifica en Windows como la unidad física principal (habitualmente Disco 0) donde reside C:.
* El pendrive se identificará por su letra de unidad asignada y su capacidad al conectarlo en un puerto USB (preferiblemente USB 3.0).


2. **Comprobar que Windows funciona:** Iniciar sesión normalmente y verificar que el sistema operativo responde sin bloqueos ni errores críticos previos.
3. **Copia de seguridad:** Copiar todos los archivos personales importantes del usuario a un soporte externo antes de realizar cualquier modificación en las particiones del disco.
4. **Permisos de administrador:** Asegurarse de disponer de las credenciales de una cuenta con privilegios de Administrador en Windows para poder ejecutar modificaciones en la configuración del sistema, desactivar el inicio rápido y consultar el estado del cifrado.

> **Aviso de seguridad:** No incluyas contraseñas, claves de recuperación de BitLocker ni datos sensibles en el repositorio Git ni en las capturas de pantalla del manual.

---

## 3. Comprobaciones y planificación del disco

Antes de modificar el almacenamiento, es obligatorio comprobar el estado real del equipo. No se debe asumir que los 250 GB están libres ni que el equipo utiliza un esquema de particionado estándar.

### Pasos para realizar las comprobaciones en Windows

1. **Capacidad y espacio:** Abrir *Este equipo* y consultar el espacio libre de la unidad `C:`. Recuerde que 250 GB comerciales no equivalen a 250 GB reales debido al factor de conversión de unidades y al espacio reservado por el fabricante y el sistema operativo.
2. **Administración de discos:**
* Pulsar la combinación `Windows + X` y seleccionar **Administración de discos**.
* Identificar las particiones existentes: partición EFI (arranque), partición de recuperación del fabricante, partición principal de Windows (`C:`) y el espacio libre o sin asignar disponible.


3. **Modo de arranque (UEFI o Legacy):**
* Pulsar `Windows + R`, escribir `msinfo32` y pulsar Enter.
* En la ventana de *Resumen del sistema*, buscar el campo **Modo de BIOS** y comprobar si indica **UEFI** o **Heredado (Legacy)**.


4. **Estilo de partición (GPT o MBR):**
* En *Administración de discos*, hacer clic derecho sobre el disco principal (ej. *Disco 0*), seleccionar **Propiedades**, ir a la pestaña **Volúmenes** y comprobar el **Estilo de partición** (Tabla de particiones GUID [GPT] o Registro de arranque maestro [MBR]).


5. **Estado de BitLocker o cifrado:**
* Abrir el Panel de control o Buscar "Administrar BitLocker" para comprobar si la unidad del sistema está cifrada. Si el cifrado está activo, **es obligatorio extraer y guardar la clave de recuperación en un lugar seguro externo** antes de continuar. Nota: Suspender la protección no equivale a descifrar la unidad, pero asegura que el sistema no bloquee el arranque al detectar cambios de hardware o particionado.


6. **Desactivar el Inicio rápido de Windows:**
* Ir a *Panel de control* > *Opciones de energía* > *Elegir el comportamiento de los botones de inicio/apagado*.
* Hacer clic en "Cambiar la configuración actualmente no disponible".
* Desmarcar la casilla **Activar inicio rápido (recomendado)** y guardar los cambios. Esto evita bloqueos en el sistema de archivos NTFS al acceder desde Ubuntu.



### Tabla de registro de datos del equipo (EQ_04)

| Parámetro | Valor observado |
| --- | --- |
| **Capacidad total del disco** | Pendiente de comprobar |
| **Espacio ocupado en C:** | Pendiente de comprobar |
| **Espacio libre disponible** | Pendiente de comprobar |
| **Modo de arranque (UEFI/Legacy)** | Pendiente de comprobar |
| **Estilo de partición (GPT/MBR)** | Pendiente de comprobar |
| **Estado de cifrado (BitLocker)** | Pendiente de comprobar |
| **Particiones detectadas** | Pendiente de comprobar |

### Planificación del espacio y reparto orientativo

* La diferencia entre el espacio libre dentro de la partición `C:` y el **espacio sin asignar** radica en que el instalador de Ubuntu necesita un espacio que no pertenezca a ninguna partición activa para crear sus propias estructuras de ficheros (`ext4` y el punto de montaje raíz `/`).
* **Reparto orientativo (sujeto a comprobación real del espacio libre):**
* **Windows 10:** Mínimo recomendado para un funcionamiento holgado de aplicaciones y actualizaciones (ej. 120-150 GB, dependiendo del espacio total disponible).
* **Ubuntu 24.04 LTS:** Espacio restante reservado para el sistema, aplicaciones de prácticas y archivos de usuario (ej. 80-100 GB).


* El instalador automatizado de Ubuntu cuenta con una herramienta que permite redimensionar la partición de Windows de manera guiada sin requerir cálculos manuales complejos previos. No obstante, si el espacio libre es inferior a 30 GB o se detectan incidencias de particionado, **se debe detener la práctica y consultar al docente**.

---

## 4. Preparación del pendrive con YUMI exFAT

### Procedimiento paso a paso

1. **Descarga de YUMI:** Obtener la versión **YUMI exFAT 1.0.4.4** desde su sitio web oficial.
2. **Descarga de la ISO:** Obtener la imagen ISO oficial de **Ubuntu 24.04 LTS** desde el portal de Ubuntu.
3. **Identificación del pendrive:** Conectar la memoria USB y verificar su letra de unidad (por ejemplo, `E:`) y su capacidad en el Explorador de archivos para evitar seleccionar el disco interno del equipo por error.
4. **Copia de seguridad del USB:** Si el pendrive contiene archivos importantes, cópielos a otra ubicación, ya que la herramienta formateará el dispositivo.
5. **Ejecución de YUMI exFAT:** Abrir la aplicación descargada. En la interfaz de la versión 1.0.4.4, seleccione la unidad USB correspondiente (asegúrese de marcar la casilla de advertencia si la hubiera).
6. **Incorporación de la distribución:** Busque en la lista de sistemas operativos la opción correspondiente a **Ubuntu** y seleccione el archivo ISO descargado previamente mediante el botón de exploración.
7. **Proceso de creación:** Haga clic en el botón de creación (*Create* o equivalente según la versión exacta) y espere a que finalice la barra de progreso y aparezca el mensaje de confirmación de finalización (*Process Complete*).

> **Nota importante:** La preparación inicial formatea y configura el sector de arranque del pendrive mediante el sistema exFAT adaptado por YUMI. Si en un futuro desea añadir otra ISO al mismo USB ya preparado, utilice la opción de gestión multiboot integrada de la herramienta en lugar de repetir el formato inicial completo. No confunda las interfaces de YUMI Legacy (basadas en BIOS clásica) con YUMI UEFI o YUMI exFAT; asegúrese de usar estrictamente la versión exFAT indicada.

---

## 5. Arranque desde el USB y prueba previa

### Pasos previos y acceso al menú de arranque

1. **Apagado completo de Windows:** Realice un apagado completo manteniendo pulsada la tecla `Shift` (Mayús) mientras hace clic en *Apagar* en el menú de inicio de Windows, o ejecute en la terminal de comandos: `shutdown /s /t 0`.
2. **Conexión del medio externo:** Conecte el pendrive preparado con YUMI exFAT en un puerto USB del ordenador del taller (EQ_04).
3. **Menú de arranque (*Boot Menu*):** Encienda el ordenador y pulse inmediatamente la tecla correspondiente al fabricante para acceder al menú de selección de dispositivos de arranque (por ejemplo, `F12` en Dell/Lenovo, `F8` o `F11` en otras placas base).
4. **Modo de arranque UEFI:** Seleccione la entrada correspondiente al pendrive precedida por la etiqueta **UEFI** para garantizar que se inicia en el mismo modo en que está configurado Windows 10.

### Uso del entorno *Live* de Ubuntu

1. En el menú de YUMI exFAT, seleccione la opción de Ubuntu y elija la versión 24.04 LTS.
2. En el menú de GRUB de arranque del instalador, seleccione la opción de probar Ubuntu sin instalar (*Try or Install Ubuntu*).
3. Una vez cargado el escritorio en modo *Live*, realice las siguientes comprobaciones de hardware:
* Verifique el funcionamiento del **teclado** y el panel táctil/ratón.
* Compruebe la correcta visualización en **pantalla** y la resolución nativa.
* Valide la conectividad de **red** (cableada o Wi-Fi).
* Compruebe que el instalador o el sistema de ficheros detecta correctamente el **disco interno** de 250 GB.



> **Advertencia sobre Secure Boot:** No se recomienda desactivar *Secure Boot* como paso universal. Si el sistema muestra un bloqueo relacionado con *Secure Boot* o una ventana emergente solicitando registrar una clave de seguridad, **detenga el procedimiento, documéntelo y consulte al docente** antes de modificar cualquier parámetro de la BIOS/UEFI.

---

## 6. Instalación guiada junto a Windows

### Decisiones del instalador de Ubuntu 24.04 LTS

Inicie el asistente de instalación desde el escritorio de la sesión en vivo y siga las siguientes pautas:

1. **Idioma y distribución de teclado:** Seleccione el idioma de la interfaz y la distribución de teclado correspondiente (ej. Español / Español con variantes).
2. **Conexión a Internet:** Conéctese a la red local del taller si el asistente lo solicita para descargar actualizaciones durante el proceso.
3. **Opciones de instalación:** Seleccione la opción de instalación normal o interactiva según prefiera, y asegúrese de marcar o desmarcar componentes adicionales de software según los criterios del taller.
4. **Tipo de instalación (Paso crítico):**
* **Acción:** Seleccionar la opción guiada **«Instalar Ubuntu junto a Windows Boot Manager»** (o texto equivalente de co-existencia).
* **Motivo de la elección:** Permite que el propio instalador gestione de forma automática la reducción del volumen de Windows sin necesidad de recalcular tablas de particiones de forma manual.
* **Resultado esperado:** El asistente mostrará una barra gráfica interactiva para ajustar el espacio asignado a cada sistema operativo.
* **Captura recomendada:** Tomar captura de pantalla de la pantalla de redimensionado de particiones y resumen previo.


5. **Zona horaria y Creación de usuario:** Introduzca su ubicación geográfica, configure el nombre de usuario, nombre del equipo y contraseña de acceso.

### Parada de revisión obligatoria con el docente

**Antes de hacer clic en el botón final de confirmación («Instalar ahora» / «Continuar»), deténgase y solicite la revisión del docente comprobando los siguientes puntos:**

* [ ] El disco interno seleccionado es el correcto (250 GB del equipo EQ_04).
* [ ] Las particiones de Windows y sus archivos se conservan (indicado visualmente en el esquema de particionado).
* [ ] El espacio asignado a Ubuntu es adecuado y no compromete el funcionamiento de Windows.
* [ ] No aparece ninguna advertencia ni opción seleccionada de «Borrar disco e instalar Ubuntu».
* [ ] La partición EFI existente se conserva intacta sin formatearse de cero.

> **Restricción estricta:** Queda totalmente prohibido seleccionar la opción de borrado completo del disco. Si por cualquier motivo **no aparece la opción de instalar junto a Ubuntu**, anote los mensajes de pantalla, detenga el procedimiento antes de realizar modificaciones en el disco y consulte al docente. No sustituya este método por un particionado manual avanzado ni modifique a ciegas parámetros como UEFI/Legacy o esquemas de control de disco (RST/RAID/AHCI).

---

## 7. Reinicio y validación de ambos sistemas

1. **Retirada del medio:** Cuando el instalador finalice y solicite reiniciar el equipo, haga clic en reiniciar y **retire el pendrive USB** en el momento en que la pantalla se apague o el sistema lo requiera, para evitar volver a entrar en el medio de instalación.
2. **Menú de arranque GRUB:** El equipo debe iniciar mostrando el menú de selección de GRUB, donde aparecerán listados **Ubuntu** y **Windows Boot Manager**.
3. **Validación de Ubuntu:** Seleccione Ubuntu y compruebe que el sistema arranca correctamente con el usuario creado.
4. **Validación de Windows:** Reinicie el equipo, seleccione **Windows Boot Manager** en el menú de GRUB y compruebe que Windows 10 inicia con normalidad.
5. **Comprobación de archivos:** Verifique en Windows que las aplicaciones instaladas previamente y los archivos de usuario se encuentran intactos. Revise mediante la *Administración de discos* la nueva estructura de particiones resultante.

> **Nota de diagnóstico:** Distinga siempre entre un sistema que no aparece reflejado en el menú de arranque GRUB (problema de configuración del gestor que se puede solucionar actualizando el GRUB) y un sistema cuyas particiones han sido eliminadas o sobrescritas accidentalmente.

---

## 8. Registro de pruebas del taller

| ID | Prueba | Resultado esperado | Resultado observado | Estado | Evidencia |
| --- | --- | --- | --- | --- | --- |
| P01 | Arranque inicial de Windows | Windows 10 inicia correctamente y sin errores previos. | Pendiente | Pendiente | `./imagenes/01-arranque-windows.png` |
| P02 | Arranque del pendrive | YUMI exFAT carga correctamente el menú de selección. | Pendiente | Pendiente | `./imagenes/02-menu-yumi.png` |
| P03 | Detección del disco y de Windows | El instalador detecta el disco de 250 GB y la presencia de Windows. | Pendiente | Pendiente | `./imagenes/03-deteccion-windows.png` |
| P04 | Disponibilidad de instalación guiada | Aparece la opción «Instalar Ubuntu junto a Windows». | Pendiente | Pendiente | `./imagenes/04-instalacion-junto.png` |
| P05 | Arranque de Ubuntu sin pendrive | Ubuntu arranca desde el disco interno tras finalizar la instalación. | Pendiente | Pendiente | `./imagenes/05-ubuntu-iniciado.png` |
| P06 | Arranque de Windows sin pendrive | Windows arranca correctamente desde el menú GRUB. | Pendiente | Pendiente | `./imagenes/06-windows-iniciado.png` |
| P07 | Conservación de archivos de Windows | Se comprueba que los datos y aplicaciones de Windows siguen accesibles. | Pendiente | Pendiente | `./imagenes/07-archivos-conservados.png` |
| P08 | Menú de selección dual-boot | El gestor GRUB permite elegir con éxito entre ambos sistemas operativos. | Pendiente | Pendiente | `./imagenes/08-menu-grub.png` |

> *Nota:* Esta tabla se completará en la versión V2 de la documentación tras la ejecución real de las pruebas en el taller. No deben marcarse como correctas las pruebas que no se hayan validado físicamente.

---

## 9. Incidencias y correcciones de V2

| ID | Paso afectado | Instrucción original de V1 | Problema observado | Corrección aplicada | Resultado de la nueva prueba | Evidencia |
| --- | --- | --- | --- | --- | --- | --- |
| - | - | - | Sin incidencias registradas en V1 | Pendiente | Pendiente | - |

> *Nota:* En esta sección se registrarán los pasos ambiguos, discrepancias en los nombres de las opciones de los menús o comprobaciones omitidas en V1 una vez se ejecute la práctica. Si una incidencia bloquea la continuación de la actividad, deberá mantenerse como pendiente o bloqueada sin afirmar que se encuentra resuelta.

---

## 10. Evidencias

Lista de capturas de pantalla que los alumnos deben obtener durante el proceso (asegúrese de recortar y ocultar cualquier información de carácter personal o credenciales privadas antes de guardarlas):

* `./imagenes/01-estado-inicial-disco.png` — Estado inicial del disco y particiones en Windows.
* `./imagenes/02-modo-arranque-sistema.png` — Información del sistema (Modo BIOS y estilo de partición).
* `./imagenes/03-preparacion-usb-yumi.png` — Pantalla de configuración del pendrive en YUMI exFAT.
* `./imagenes/04-opcion-instalacion-junto.png` — Pantalla del instalador seleccionando la opción de instalación conjunta.
* `./imagenes/05-reparto-espacio-previo.png` — Ajuste del espacio en el disco y resumen antes de confirmar.
* `./imagenes/06-menu-arranque-grub.png` — Menú GRUB mostrando ambos sistemas operativos.
* `./imagenes/07-escritorio-ubuntu.png` — Ubuntu ejecutándose desde el disco interno.
* `./imagenes/08-escritorio-windows.png` — Windows 10 iniciado correctamente tras el proceso.
* `./imagenes/09-estado-final-particiones.png` — Vista final de los volúmenes y particiones en el sistema.

---

## 11. Historial de versiones

| Versión | Fecha | Autoría | Cambios | Estado de validación |
| --- | --- | --- | --- | --- |
| V1 | 17/12/2026 | Grupo 4 (IA Gemini 4 Neon) | Redacción inicial del manual técnico guiado. | Borrador no probado |
| V2 | [Pendiente] | Grupo 4 | [Actualización tras pruebas en taller] | Pendiente de validación |

### Consideraciones sobre el versionado:

* El alumnado conservará la versión V1 intacta en el repositorio sin sobrescribirla directamente.
* La versión V2 partirá de una copia de V1 y añadirá las correcciones y resultados observados.
* El uso de commits en Git permitirá auditar y seguir la evolución de los cambios en el documento.
* **Aviso importante:** Realizar un commit en Git, revertir cambios o cambiar de versión en el documento de texto **no revierte ni modifica los cambios realizados en el disco duro físico** del ordenador del taller.

---

## 12. Conclusiones para presentar a los compañeros

*(Apartado preparado para completar de manera colaborativa tras la realización práctica en el taller)*

* ¿Se pudo seguir el manual inicial sin desviaciones críticas?
* ¿Qué instrucciones del procedimiento resultaron completamente correctas?
* ¿Qué errores, omisiones o ambigüedades aparecieron durante la ejecución?
* ¿Qué modificaciones exactas se introdujeron en la versión V2?
* ¿Arrancan correctamente ambos sistemas operativos conservando la integridad de Windows?
* ¿Qué aspectos o tareas han quedado pendientes de revisión?
* ¿Recomendaríais este manual técnico a otro equipo de compañeros? ¿Por qué?

---

## 13. Fuentes consultadas

*Nota: La consulta de la siguiente documentación oficial debe verificarse directamente en los portales correspondientes:*

* **Documentación oficial de Ubuntu:** Guías de instalación dual-boot y particionamiento en sistemas UEFI (Sitio oficial de Ubuntu / Canonical).
* **Soporte de Microsoft Windows:** Documentación técnica sobre Administración de discos, desactivación de Inicio rápido y gestión de arranque UEFI/GPT (Microsoft Learn).
* **YUMI exFAT Documentation:** Guías de uso y compatibilidad de herramientas de arranque multibota (PenSafe / FlashBoot resources oficiales de YUMI).
# CL3 - Entorno: IDE, configurar y probar

Indice evolutivo del las clases del taller + libros y webs de referencia:

[GitHub - Jcspoza/2526_PyR_Index: Curso Programación y Robotica 2025 2026 - CMM BML](https://github.com/Jcspoza/2526_PyR_Index)

## Clase 3 - Indice - 90 minutos

- Materiales y links a información 

- ¿Por qué necesitamos un entorno para programar en Python y en micropython? – 15 minutos

- IDE elegido : [Thonny](https://thonny.org/)  – 15 min

- Instalación de Thonny : Opciones para configurar Python + Thonny en PC  > Lo hacemos – 30 mins
  
  - Simple: solo Thonny
  
  - Compleja:
    
    - Instalar Python
    
    - Luego instalar Thony

- Probar que Python+Thony esta OK - 20 mins
  
  - Probar un programa en Python : cada alumno
  
  - Probar micropython : solo profesor

- Preguntas sobre la Clase 1 - 10 minutos

## Materiales y links a informacion

| Material                                                                                                              | Descripcion                                                                                                                     | Kit SF |
| --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- | ------ |
| [Protoboard 400 o 700](https://docs.sunfounder.com/projects/kepler-kit/en/latest/component/component_breadboard.html) | Placa para prototipos ver apartado [Uso de la protoboard](https://github.com/Jcspoza/2526CL1_R_CircElect0#uso-de-la-protoboard) | SI     |
| [Cables dupond M-M](https://docs.sunfounder.com/projects/kepler-kit/en/latest/component/component_wire.html)          | Sirven para hacer conexiones en protoboard                                                                                      | SI     |
| Led x2                                                                                                                |                                                                                                                                 | SI     |
| Resistencia 220 ohm                                                                                                   |                                                                                                                                 | SI     |

Demo de Thonny: [Introducing Thonny - YouTube](https://youtu.be/nwIgxrXP-X4?si=4JsQokyqNfZBCTYI)

### Tabla resumen de programas

| Programa                                               | Lenguaje | HW si Robotica y Notas                             | Objetivo de Aprendizaje   |
| ------------------------------------------------------ | -------- | -------------------------------------------------- | ------------------------- |
| [Hola mundo](./P_holamundo.py)                         | Python   | Input() no funciona con algunos IDE python on line | Primer programa de Python |
| [R_2425CL0_Exblink_v1_2.py](R_2425CL0_Exblink_v1_2.py) | uPython  | LED + resitencia en GPIO16                         |                           |

### 

### Recomendaciones de estudio despues de la clase

Ayuda de Thony y

**+**

Leer capitulo 2 de libro "Invent with python"" [Chapter 2 - Writing Programs](https://inventwithpython.com/invent4thed/chapter2.html), que muestra un IDE muy sencillo que viene con el propio Python y que se llama IDLE

---

## ¿Por qué necesitamos un entorno para programar en Python? – 10 minutos

Los entornos desarrollo integrados, o como se denominan en inglés IDEs (Integrated Development Environment), **son aplicaciones que ayudan a desarrollar proyectos de forma fácil y efectiva**.

**<u>IMPORTANTE: </u>**

**Para programar en Python ( al igual que con otros lenguajes) hay que tener instalado el Interprete de Python**. El entorno de programación, o <u>IDE es como una capa adicional que necesita por debajo al interprete.</u>

Veamos algunas ventajas de programar con un IDE 

1. Facilita la edicion de codigo

2. Autocompletar codigo

3. Debugger  integrado : ejecutar paso a paso , colocar puntos de parada y visualizacion, etc

4. Control de versiones / Integración con GIT

5. Gestión de Paquetes

6. Soporte de entornos virtuales (VE) para proyectos 

7. Navegación eficiente en el codigo

8. Extensible en funcionalidades con plug-ins

9. Terminal integrado : Shell y Consola

## ¿Porque necesitamos un IDE para programar micropython con la micro Controladora Pico w/2w?

Además de lo ya comentado para programar en Python, en el caso de los micro controladores necesitamos

1. <u>SOLO SI EL LENGUAJE ES 'C' O SIMILAR</u> : **Compilar** los programas para obtener un ejecutable

2. **Cargar** el/los programa/s (ejecutables) en la memoria de la micro controladora

3. SOLO SI EL LENGUAJE ES uPYTHON :**Manejar** la memoria interna de la micro controladora

## Alternativas de IDE´s y razones para elegir uno para el Taller de CMM BML

Hay muchos entornos de desarrollo para Python y varios para microPython. Las razones para eleguir uno u otro para el curso son :

1. **Facilidad de aprendizaje** ( learning curve )

2. Que **sirva tanto para Python como para microPython** ( con alguna diferencia de uso) 

3. Que este **mantenido**

4. Que sea **gratis**

Posibles IDES son 

¡Hola Jose! Aquí tienes una lista de IDEs gratuitos para programar en Python, ideales tanto para docentes como para estudiantes:

### 🧠 IDEs gratuitos recomendados para Python (mantenidos)

| IDE                             | Características principales                                                                        | Plataforma                          | Python y microPython                   | Nivel                    |
| ------------------------------- | -------------------------------------------------------------------------------------------------- | ----------------------------------- | -------------------------------------- | ------------------------ |
| **PyCharm Community**           | Autocompletado inteligente, depuración, integración con Git. Versión gratuita del popular PyCharm. | Windows, macOS, Linux               | **Si** con plug-in                     | Avanzado                 |
| **Thonny**                      | Muy sencillo, ideal para principiantes. Incluye depurador visual y gestión de variables.           | Windows, macOS, Linux               | **SI**                                 | Principiantes y docentes |
| **Arduino Lab for MicroPython** | Recientemente lanzado. Avalado por Arduino                                                         | Windows, macOS, Linux + versión web | NO                                     |                          |
| **IDLE**                        | Viene con Python por defecto. Ligero y funcional para tareas básicas.                              | Windows, macOS, Linux               | NO                                     |                          |
| **Visual Studio Code**          | Editor versátil con extensiones para Python. Depuración, terminal integrada, Git.                  | Windows, macOS, Linux               | **SI** con extension pico-go o similar | Avanzado                 |

### 

## 🛠️ IDE elegido : [Thonny](https://thonny.org/)

Thony tiene la mayoría de las ventajas descritas arriba , y a la vez es sencillo para principiantes:

[Introducing Thonny - YouTube](https://youtu.be/nwIgxrXP-X4?si=eb19qXyd4cJWSYng)

## Instalación de Thonny > Lo hacemos paso a paso – 30'

Instalación de Thonny : Opciones para configurar Python + Thonny en PC 

1. Simple: solo Thonny ( que ya incluye un interprete Python) 

2. Compleja ( no la veremos) 
   
   - Instalar Python
   
   - Luego instalar Thony

Vamos a hacer **la instalación simple** que incluye un interprete Python. 

=> Si tenemos un portátil propio que podamos traer a clase elegiremos la instalación 

**Installer with 64-bit Python 3.10****, requires 64-bit Windows 8.1 / 10 / 11  
[thonny-4.1.6.exe (21 MB)](https://github.com/thonny/thonny/releases/download/v4.1.6/thonny-4.1.6.exe)

=> Si tenemos un PC fijo, elegimos la opcion de instalacion portail con pendrive USB:

**Portable variant with 64-bit Python 3.10**  
[thonny-4.1.6-windows-portable.zip (31 MB)](https://github.com/thonny/thonny/releases/download/v4.1.6/thonny-4.1.6-windows-portable.zip)

![](C:\Users\josec\OneDrive\Documentos\03_MAKER\MK_PROJECTS\CMM_MK_2410O_J25\2425CL1_Entorno\doc\instalar_thonny.png)

## Probar que Thonny esta OK - 20 mins

### Probar entorno Python de Thonny cada alumno - 15'

Ejecutamos Thonny y probamos:

1. La consola de comandos con operaciones tipo calculadora, y 

2. Con un programa pequeño

![](C:\Users\josec\OneDrive\Documentos\03_MAKER\MK_PROJECTS\CMM_MK_2410O_J25\2425CL1_Entorno\doc\prueba_hola.png)

### Probar entorno micropython de Thonny : solo profesor - 5'

Se muestra como programar con Pico_ W / 2W + micropython:

1. Conectar una tarjeta Rapsberry Pi Pico o Pico W a un USB

2. Hay que cambiar el interprete en Thonny a microPython Rapsberry Pi Pico

3. Conectar al puerto de la Pico o Pico W

4. Cargar el programa de test blink

5. Ejecutar en la Pico

![](C:\Users\josec\OneDrive\Documentos\03_MAKER\MK_PROJECTS\CMM_MK_2410O_J25\2425CL1_Entorno\doc\prueba_blink.png)

## Configurar un tarjeta Pico _ / W / 2W para usar micropython

Las tarjetas micro controladoras Pico _ 2 / W / 2W, basadas en los chips **RP2040** y **RP2350**,se pueden programar en varios lenguajes :

### Lenguajes compatibles con Raspberry Pi Pico 2W

| Lenguaje                 | Características principales                                                                                                                            |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **MicroPython**          | Muy popular en educación. Fácil de aprender, ideal para prototipos rápidos y proyectos con sensores.                                                   |
| **Arduino IDE**          | Parecido a C++ usando el estilo clásico de Arduino. Esto da acceso a muchas librerías y funciones conocidas. Requiere configuración del IDE de arduino |
| **C/C++ (con Pico SDK)** | Máximo control del hardware, rendimiento óptimo. Requiere más configuración pero es muy potente.                                                       |
| **CircuitPython**        | Variante de MicroPython desarrollada por Adafruit. Muy amigable para principiantes, con muchas librerías.                                              |
| **Rust**                 | Moderno, seguro y eficiente. Ideal para proyectos avanzados, aunque con curva de aprendizaje.                                                          |
| **TinyGo**               | Versión ligera de Go para microcontroladores. Promete eficiencia y facilidad, aún en desarrollo.                                                       |
| **Assembly (ARM)**       | Para control absoluto del hardware, aunque poco usado salvo en casos muy específicos.                                                                  |

### Pasos para configurar la Pico _/ 2 / w /2W con micropython por primera vez

#### Opcion configuración manual

[MicroPython - Raspberry Pi Documentation drag-and-drop-micropython](https://www.raspberrypi.com/documentation/microcontrollers/micropython.html#drag-and-drop-micropython)

o el tutorial de Sunfounder

[1.3 Install MicroPython on Your Pico &mdash; SunFounder Pico 2 W Starter Kit for Raspberry Pi Pico 2 W documentation](https://docs.sunfounder.com/projects/pico-2w-kit/en/latest/pyproject/python_start/install_micropython_to_pico.html)

#### Opcion configuración con Thonny

Se hará paso a paso con los alumnos. 

Ver el tutorial de sunfounder para Pico 2 ( para Pico 2w es muy similar)

[1.3 Install MicroPython on Your Pico2 &mdash; SunFounder Newton Lab Kit for Raspberry Pi Pico 2 1.0 documentation](https://docs.sunfounder.com/projects/newton-lab-kit/en/latest/pyproject/python_start/install_micropython_pico.html)



## Preguntas sobre la Clase 1 - 10 minutos

Sección para que los alumnos pregunten sus dudas durante la clase

---

TO DO :

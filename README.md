# Periférico Maestro I²C — KUBIX

Este repositorio documenta el diseño e implementación de un **controlador maestro I²C** para la consola de videojuegos KUBIX del curso Diseño Digital 1. El periférico se integra al SoC basado en **FemtoRV32** mediante registros mapeados en memoria (MMIO) y permite la comunicación con una memoria EEPROM externa para almacenar y recuperar información del juego, como los puntajes.

El desarrollo sigue la metodología del proyecto: **especificación → modelo y arquitectura → implementación RTL → integración hardware-software**. El procesador FemtoRV32 se utiliza como plataforma de ejecución; el trabajo del equipo se concentra en el periférico I²C y en el software necesario para utilizarlo.

## Guía de evaluación

Esta sección permite acceder directamente a la documentación y los archivos relacionados con cada criterio de desarrollo.

| Criterio | Contenido | Documentos y archivos |
|---|---|---|
| **C1. Especificaciones y restricciones** | Propósito del periférico, interfaces, señales, mapa de memoria, registros CSR y restricciones eléctricas/temporales. | [Especificaciones y restricciones](docs/Especificaciones_y_restricciones.md) · [Protocolo I²C](docs/datasheets/I2C.md) · [EEPROM](docs/datasheets/EEPROM.md) |
| **C2. Modelo y arquitectura del sistema** | Organización funcional del periférico, relación entre el SoC, el controlador I²C y la EEPROM, y flujo de almacenamiento de puntajes. | [Modelo y arquitectura I²C](diagramas/Modelo_y_arquitectura_I2C.md) · [Diagrama de bloques](diagramas/Diagrama_de_bloques_I2C.md) · [Flujo de almacenamiento de puntajes](diagramas/Almacenamiento_y_visualizacion_de_puntajes.md) |
| **C3. Implementación técnica** | Descripción RTL del adaptador de bus, banco de registros y núcleo maestro I²C; automatización de las tareas de construcción. | [Adaptador `perip_i2c.v`](rtl/perip_i2c.v) · [Registros `peripheral_i2c.v`](rtl/peripheral_i2c.v) · [Núcleo `i2c_master_core.v`](rtl/i2c_master_core.v) · [Makefile](rtl/Makefile) |
| **C4. Integración hardware-software** | Acceso al periférico desde C, definición de registros y rutinas para la comunicación con la EEPROM. | [README del firmware](firmware/README.md) · [`i2c_regs.h`](firmware/i2c_regs.h) · [`hwi2c.h`](firmware/hwi2c.h) · [`hwi2c.c`](firmware/hwi2c.c) · [Código de acceso a EEPROM](firmware/i2c_eeprom.c) |

## Recorrido general del sistema

El procesador accede al periférico mediante el mapa MMIO del SoC. El controlador recibe los comandos a través de sus registros CSR, ejecuta las operaciones del protocolo I²C y se comunica por las líneas `SCL` y `SDA` con la EEPROM externa. El firmware proporciona las funciones de software para configurar el controlador y solicitar operaciones de lectura y escritura.

**Dirección asignada en el mapa del SoC:** `0x00460000 – 0x0046FFFF`.

[Consultar el diagrama general de bloques](diagramas/Diagrama_de_bloques_I2C.md).

## Organización del repositorio

| Directorio | Propósito |
|---|---|
| [`rtl/`](rtl/) | Módulos Verilog del periférico y Makefile. |
| [`firmware/`](firmware/) | Driver C y rutinas de acceso a EEPROM. |
| [`docs/`](docs/) | Especificaciones, guía de archivos y referencias técnicas. |
| [`diagramas/`](diagramas/) | Diagramas de arquitectura y funcionamiento del sistema. |
| [`planificacion/`](planificacion/) | Organización y seguimiento de actividades mediante GitHub Projects. |
| [`demo_colorlight/I9_CRIUS_definitivo/`](demo_colorlight/I9_CRIUS_definitivo/) | Espacio destinado a la documentación y evidencias de implementación en FPGA Colorlight i9. |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/tarea.yml) | Plantilla para registrar tareas del proyecto. |

Para conocer la ubicación y función de los archivos con mayor detalle, consultar la [Guía de archivos y estructura del repositorio](docs/GUIA_DE_ARCHIVOS.md).

## Planificación y seguimiento

La planificación de actividades, responsables, fechas, dependencias y evidencias se organiza mediante GitHub Projects. La guía de trabajo se encuentra en [Planificación del proyecto](planificacion/README.md).

---

**Proyecto:** Controlador Maestro I²C — KUBIX  
**Curso:** Diseño Digital 1  
**Plataforma:** SoC FemtoRV32 · FPGA · EEPROM externa

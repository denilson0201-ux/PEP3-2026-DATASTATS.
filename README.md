# DataStats

**Sistema de encuesta digital y análisis de la experiencia de los usuarios con proveedores de Internet en Bolivia.**

Proyecto académico de la materia **Probabilidad y Estadística**  
Carrera: Ingeniería de Sistemas  
Cochabamba, Bolivia · 2026

---

## Descripción del proyecto

DataStats es una aplicación de escritorio desarrollada para registrar, consultar y organizar información sobre la experiencia de los usuarios con sus proveedores de servicios de Internet (ISP) en Bolivia.

El sistema permite recopilar respuestas mediante un formulario digital y almacenarlas para su posterior consulta y análisis. La información está orientada a conocer la percepción de los usuarios sobre aspectos como el proveedor contratado, el costo del servicio, la velocidad de conexión, la satisfacción y los problemas experimentados.

Entre los proveedores considerados se encuentran Entel, Tigo, Viva y otros.

## Objetivo

Desarrollar una aplicación de escritorio que facilite la recolección y organización de información sobre la experiencia de los usuarios con los proveedores de Internet en Bolivia, permitiendo disponer de datos para su análisis mediante herramientas estadísticas.

## Tecnologías utilizadas

| Tecnología | Utilidad |
|---|---|
| C# | Lenguaje de programación utilizado para desarrollar el sistema. |
| Windows Forms | Tecnología utilizada para construir la interfaz gráfica de la aplicación. |
| .NET 10 | Plataforma de desarrollo y ejecución del programa. |
| Visual Studio Community | Entorno de desarrollo utilizado. |
| CSV | Formato utilizado para almacenar las respuestas de las encuestas. |
| GitHub | Control de versiones y almacenamiento del código fuente. |

## Funcionamiento del sistema

DataStats está organizado en diferentes secciones que permiten trabajar con las encuestas.

### 1. Menú principal

Es la pantalla inicial de la aplicación. Desde ella se puede acceder a las principales opciones del sistema:

- Nueva encuesta.
- Ver resultados.
- Consultar encuestas.
- Información.
- Salir.

### 2. Registro de encuestas

El sistema dispone de un formulario digital para registrar la experiencia de los usuarios con su proveedor de Internet.

El cuestionario contempla preguntas relacionadas con:

- Proveedor de Internet utilizado.
- Pago mensual del servicio.
- Velocidad de conexión contratada.
- Nivel de satisfacción.
- Estabilidad del servicio.
- Problemas experimentados.
- Recomendación del proveedor.
- Aspectos que deberían mejorar.

### 3. Almacenamiento de información

Las respuestas se almacenan en archivos CSV, lo que permite conservar los registros y utilizarlos posteriormente para su consulta y procesamiento.

### 4. Consulta de encuestas

La aplicación cuenta con una sección destinada a consultar los registros almacenados, facilitando la revisión de la información recopilada.

### 5. Análisis estadístico

La información recopilada constituye la base para el análisis estadístico del proyecto. Se consideran medidas y procedimientos como frecuencias, porcentajes, promedios y tablas de resumen, de acuerdo con las variables de la encuesta.

---

## Estructura del proyecto

El código fuente está organizado para separar la interfaz gráfica, los modelos de información, los servicios y el almacenamiento de datos.

| Carpeta | Función |
|---|---|
| `Forms/` | Formularios e interfaces de Windows Forms. |
| `Models/` | Clases que representan la información de las encuestas. |
| `Services/` | Lógica para guardar y recuperar información. |
| `Data/` | Archivos utilizados para almacenar los registros. |

La estructura facilita el mantenimiento del código y la incorporación de nuevas funcionalidades.

## Equipo de trabajo

| Integrante | Responsabilidad |
|---|---|
| Tiago Niño de Guzmán Salazar | Diseño y planificación de la encuesta. |
| Liliana Chambi Colque | Recolección y organización de datos. |
| Juan Denilson Mamani Quispe | Análisis de resultados. |

**Docente:** Diego Patrick Cárdenas Sejas  
**Carrera:** Ingeniería de Sistemas

## Requisitos para ejecutar el proyecto

- Windows.
- Visual Studio Community.
- .NET 10 SDK.
- Archivos del proyecto DataStats.

## Cómo ejecutar el proyecto

1. Descargar o clonar el repositorio.
2. Abrir la solución del proyecto en Visual Studio.
3. Comprobar que se encuentre instalado .NET 10.
4. Establecer el proyecto de Windows Forms como proyecto de inicio.
5. Ejecutar la aplicación mediante el botón **Iniciar** de Visual Studio.

## Datos de las encuestas

Los registros recopilados se utilizan como fuente de información para el trabajo estadístico.

Se busca trabajar con respuestas reales de usuarios sobre sus experiencias con los proveedores de Internet en Bolivia. Los datos deben conservar su procedencia y no deben presentarse registros simulados como si fueran respuestas reales.

Los archivos CSV permiten organizar la información y facilitar su utilización en el análisis del proyecto.

## Control de versiones

El proyecto utiliza GitHub para conservar el código fuente y registrar los cambios realizados durante su desarrollo.

Se procura mantener una organización del trabajo mediante commits y ramas, preservando los avances de cada etapa del proyecto.

---

**DataStats — Ingeniería de Sistemas · Probabilidad y Estadística · 2026**

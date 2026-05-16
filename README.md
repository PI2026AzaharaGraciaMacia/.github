# Organización GitHub: Sistema Gestor de Reservas Genérico

Esta organización de GitHub centraliza los repositorios del proyecto **Sistema Gestor de Reservas Genérico**, con el objetivo de agrupar en un único espacio el código Java, los scripts SQL de MariaDB, la documentación de la API y otros recursos asociados al desarrollo. 

## Propósito

La finalidad de esta organización es mantener separados los componentes del sistema por responsabilidad técnica, pero unidos bajo una misma identidad de proyecto.

## Repositorios principales

La organización puede estructurarse alrededor de repositorios como los siguientes:

| Repositorio | Contenido |
|-------------|-----------|
| `CodigoSistemaReservas` | Código fuente Java del sistema gestor de reservas. |
| `scriptsSQLSistemaGestorReservas` | Scripts SQL para la creación y gestión de la base de datos MariaDB. |
| `DocumentacionSistemaGestorReservas` | Documentación de la API del sistema. |
| `InstalacionXAMPPyNAS` | PDFs con las entregas realizadas para SI |
| `.github` | Configuración común y README del perfil de la organización. |

## Visión del proyecto

El Sistema Gestor de Reservas Genérico está pensado como una solución modular para administrar usuarios, recursos, disponibilidad y reservas en distintos contextos de uso, como aulas, salas, equipamiento, citas o servicios. La separación por repositorios facilita el mantenimiento independiente de la base de datos, la lógica de aplicación, la documentación técnica y la documentación de integración.

## Uso previsto

Este README actúa como punto de entrada al proyecto y permite a cualquier visitante comprender rápidamente qué contiene la organización, cómo se divide el sistema y qué repositorio debe consultar según su necesidad. Este enfoque mejora la navegación cuando el proyecto no se concentra en un único repositorio, sino en varios componentes especializados.

## Ejemplo de navegación

Un recorrido típico dentro de la organización podría ser:

1. Consultar `CodigoSistemaReservas` para revisar la lógica de negocio y la implementación en Java.
2. Acceder a `scriptsSQLSistemaGestorReservas` para desplegar la base de datos.
3. Revisar `DocumentacionSistemaGestorReservas` para conocer endpoints, estructuras JSON y uso de la API.

## Autoría

Azahara Gracia Maciá 1ºDAWs

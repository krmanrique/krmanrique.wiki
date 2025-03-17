## Requerimientos Funcionales

| ID  | Descripción |
|-----|--------------------------------------------------|
| RF1 | Permitir que el sistema almacene un listado de estudiantes. |
| RF2 | Permitir que el sistema agregue nuevos estudiantes. |
| RF3 | Permitir que el sistema busque estudiantes en la lista. |
| RF4 | Permitir que el sistema ordene la lista de estudiantes según criterios específicos. |
| RF5 | Permitir que el sistema edite la información de un estudiante existente. |
| RF6 | Permitir que el sistema elimine estudiantes de la lista. |
| RF7 | Permitir que el sistema muestre estadísticas básicas de los estudiantes (Prom edad, notas E.T.C). |
| RF8 | Permitir que el sistema exporte la lista de estudiantes a un archivo (CSV, Excel, E.T.C). |
| RF9 | Permitir que el sistema importe una lista de estudiantes desde un archivo. |



## Requerimientos No Funcionales

| ID  | Descripción |
|-----|--------------------------------------------------------------------------------------------|
| RNF1 | El sistema debe responder a la búsqueda de estudiantes en menos de 2 segundos. |
| RNF2 | El sistema debe tener la capacidad de almacenar 1.000 registros sin degradar el rendimiento. |
| RNF3 | El sistema debe tener una interfaz intuitiva y fácil de usar. |
| RNF4 | El sistema debe garantizar la seguridad de los datos de los estudiantes.|
| RNF5 | El sistema debe ser compatible con los principales navegadores web (Chrome, Firefox, Edge).|
| RNF6 | El sistema debe ser escalable para manejar un aumento en el número de estudiantes.|
| RNF7 | El sistema debe tener un tiempo de disponibilidad del 99.9% (alta disponibilidad).|
| RNF8 | El sistema debe permitir la realización de copias de seguridad de los datos de manera regular.|
| RNF9 | El sistema debe ser fácilmente mantenible y extensible para futuras actualizaciones.|

## Atributos de Calidad a Priorizar

- **Usabilidad:** Interfaz intuitiva para facilitar su uso por parte de los docentes.
- **Eficiencia:** Respuestas rápidas en la búsqueda y ordenamiento de estudiantes.
- **Escalabilidad:** Soporte para grandes volúmenes de datos sin degradación del rendimiento.

# Arquitectura de Software y Decisiones de Diseño

## 1. Introducción

Este documento describe la arquitectura de software elegida para la gestión de estudiantes en un salón de clases. La solución está diseñada para ser escalable, eficiente y fácil de mantener, permitiendo la búsqueda y organización de los estudiantes mediante una interfaz intuitiva.

## 2. Estilo Arquitectónico

Se ha seleccionado el patrón **Modelo-Vista-Controlador (MVC)** como base de la arquitectura, ya que permite una mejor organización del código y facilita la escalabilidad del sistema.

- **Modelo (M):** Define la estructura de los datos y maneja la lógica de almacenamiento y recuperación en la base de datos.
- **Vista (V):** Proporciona la interfaz gráfica para la interacción con el usuario.
- **Controlador (C):** Gestiona las solicitudes del usuario, interactúa con el modelo y actualiza la vista.

## 3. Tecnologías y Herramientas

- **Backend:** Django (Python).
- **Base de Datos:** PostgreSQL, elegida por su estabilidad, seguridad y capacidad de escalabilidad.
- **Frontend:** HTML, CSS y JavaScript para el desarrollo de la interfaz de usuario.
- **Despliegue:** Docker + Servidor en la nube (Heroku o AWS).

## 4. Decisiones de Diseño Clave

Se optó por una base de datos relacional debido a la necesidad de mantener la integridad y estructura de los datos de los estudiantes. Además, se implementarán índices en la base de datos para mejorar el rendimiento en la búsqueda. Se aplicarán técnicas de paginación y caché para optimizar el acceso a grandes volúmenes de datos, garantizando tiempos de respuesta rápidos y una experiencia fluida para el usuario.





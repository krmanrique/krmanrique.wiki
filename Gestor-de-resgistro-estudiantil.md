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

---

## Atributos de Calidad a Priorizar

- **Usabilidad:** Interfaz intuitiva para facilitar su uso por parte de los docentes.
- **Eficiencia:** Respuestas rápidas en la búsqueda y ordenamiento de estudiantes.
- **Escalabilidad:** Soporte para grandes volúmenes de datos sin degradación del rendimiento.

---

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

---

## Historias de Usuario

| ID  | Historia |
|-----|----------------------------------------------------------------------------------------------|
| HU1 | Como profesor, quiero buscar un estudiante en la lista por su nombre para encontrarlo rápidamente. |
| HU2 | Como profesor, quiero buscar un estudiante en la lista por su edad para identificarlo fácilmente. |
| HU3 | Como profesor, quiero ordenar la lista de estudiantes por nombre para visualizar la información de manera organizada. |
| HU4 | Como profesor, quiero ordenar la lista de estudiantes por edad para facilitar la agrupación por rangos de edad. |
| HU5 | Como profesor, quiero eliminar un estudiante del sistema para mantener actualizada la lista. |
| HU6 | Como profesor, quiero actualizar la información de un estudiante para corregir errores o cambios en sus datos. |

---

# Requerimientos Arquitectónicamente Significativos (ASR)

## 1. Capacidad de Crecimiento
  **Definición:** El sistema necesita adaptarse al incremento progresivo de usuarios estudiantes manteniendo óptimos niveles de desempeño.
  **Efectos sobre la Arquitectura:**
   * Incorporación de una base de datos relacional con indexación para potenciar consultas y clasificaciones.
   * Implementación de sistemas de paginación en las solicitudes para evitar la saturación del motor de base de datos.
   * Planificación de expansión horizontal mediante distribución de carga ante demandas elevadas.

## 2. Velocidad y Optimización
  **Definición:** Los procesos de exploración y ordenamiento de perfiles estudiantiles deben ejecutarse en un tiempo máximo de 2 segundos para conjuntos de hasta 1.000 expedientes.
  **Efectos sobre la Arquitectura:**
   * Aplicación estratégica de índices en el repositorio de datos para acelerar las operaciones de consulta.
   * Utilización de mecanismos de memoria caché para minimizar solicitudes redundantes.
   * Desarrollo con estructuras de datos altamente eficientes como árboles equilibrados para maximizar la rapidez en búsquedas.

## 3. Facilidad de Actualización y Estructura Modular
  **Definición:** El diseño arquitectónico debe facilitar la incorporación de cambios y perfeccionamientos sin comprometer la operatividad general del sistema.
  **Efectos sobre la Arquitectura:**
   * Integración del paradigma Modelo-Vista-Controlador (MVC) para lograr una clara separación de funciones.
   * Aprovechamiento de la inyección de dependencias para reducir el acoplamiento entre componentes.
   * Estructuración del código en módulos independientes para facilitar la integración futura de nuevas características.

## 4. Protección y Administración de Permisos
  **Definición:** El acceso a la modificación de información estudiantil estará restringido exclusivamente a usuarios con credenciales verificadas.
  **Efectos sobre la Arquitectura:**
   * Construcción de un sistema de autenticación y autorización jerárquica mediante tecnologías JWT u OAuth.
   * Implementación de técnicas de encriptación para datos confidenciales almacenados.
   * Establecimiento de defensas contra ataques de inyección SQL y validadores rigurosos de entrada para reducir vulnerabilidades potenciales.

## 5. Continuidad Operativa y Fiabilidad
  **Definición:** La plataforma debe asegurar una tasa de funcionamiento ininterrumpido superior al 99.9%.
  **Efectos sobre la Arquitectura:**
   * Despliegue en infraestructura cloud con garantías de alta disponibilidad (AWS, Azure, Heroku).
   * Configuración de respaldos periódicos automatizados de la información para salvaguardar datos críticos.
   * Implementación de sistemas de monitorización y registro de incidencias para identificar y resolver problemas proactivamente.

---

# Codigo

class Estudiante:

    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad

    def __repr__(self):
        return f"{self.nombre}, {self.edad} años"

class SistemaEstudiantes:

    def __init__(self):
        self.estudiantes = []

    def agregar_estudiante(self):
        nombre = input("Ingrese el nombre: ")
        edad = input("Ingrese la edad: ")
        self.estudiantes.append(Estudiante(nombre, int(edad)))
        print("Estudiante agregado con éxito.")

    def buscar_estudiante(self):
        criterio = input("Buscar por (nombre/edad): ").strip().lower()
        valor = input("Ingrese el valor de búsqueda: ").strip()
        
        resultados = [e for e in self.estudiantes if (criterio == "nombre" and e.nombre == valor) or 
                      (criterio == "edad" and str(e.edad) == valor)]
        
        if resultados:
            print("Resultados:", resultados)
        else:
            print("No se encontraron coincidencias.")

    def ordenar_estudiantes(self):
        criterio = input("Ordenar por (nombre/edad): ").strip().lower()
        invertido = input("Orden inverso? (s/n): ").strip().lower() == "s"
        
        if criterio == "nombre":
            self.estudiantes.sort(key=lambda e: e.nombre, reverse=invertido)
        elif criterio == "edad":
            self.estudiantes.sort(key=lambda e: e.edad, reverse=invertido)
        
        print("Lista ordenada:", self.estudiantes)

    def ejecutar(self):
        while True:
            opcion = input("\n1. Agregar\n2. Buscar\n3. Ordenar\n4. Salir\nSeleccione una opción: ")
            if opcion == "1":
                self.agregar_estudiante()
            elif opcion == "2":
                self.buscar_estudiante()
            elif opcion == "3":
                self.ordenar_estudiantes()
            elif opcion == "4":
                print("Saliendo del sistema...")
                break
            else:
                print("Opción inválida, intente de nuevo.")

sistema = SistemaEstudiantes()
sistema.ejecutar()

## Características

- **Código compacto y eficiente**: Implementación clara con pocas líneas.  
- **Funciones esenciales**: Permite agregar, buscar y organizar la información.  
- **Búsqueda flexible**: Encuentra datos según nombre o edad de manera dinámica.  
- **Ordenamiento adaptable**: Organiza la lista en orden ascendente o descendente.  
- **Interacción sencilla**: Interfaz directa para facilitar su uso en consola.  

---

## Ejemplo de uso

1. **Añadir un estudiante**  
2. **Realizar una búsqueda**  
3. **Ordenar la lista**  
4. **Salir del programa**  

### **Caso práctico**  

El usuario ingresa la siguiente información:  

```plaintext
Opción 1:  
Nombre: Laura  
Edad: 25  

Opción 2:  
Buscar por (nombre/edad): nombre  
Valor: Laura  
Resultados: [{'nombre': 'Laura', 'edad': 25}]

Opción 3:  
Ordenar por (nombre/edad): edad  
Orden inverso? (s/n): s  
Lista ordenada: [{'nombre': 'Laura', 'edad': 25}]

---

## Enlace reositorio:
[Texto del enlace](https://github.com/krmanrique/krmanrique/wiki/Gestor-de-resgistro-estudiantil)

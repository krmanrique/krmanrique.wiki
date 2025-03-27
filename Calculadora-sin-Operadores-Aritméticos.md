## Requerimientos Funcionales

| ID  | Descripción |
|-----|--------------------------------------------------|
| RF1 | Permitir mostrar menu al usuario |
| RF2 | Permitir seleccionar que tipo de operación desea realizar (suma, resta, multiplicación y división) |
| RF3 | Permitir al sistema realizar operaciones sin utilizar operadores aritmeticos. |
| RF4 | Permitir al sistema solicitar dos numeros cuando el usuario lo requiera. |
| RF5 | Permitir que el sistema muestre el resultado en pantalla. |
| RF6 | Permitir que el sistema realice varias operaciones sin finalizar el programa. |
| RF7 | Permitir que el sistema finalice solo cuando el usuario lo requiera. |

## Requerimientos No Funcionales

| ID   | Descripción |
|------|------------------------------------------------------|
| RNF1 | El sistema debe responder en menos de 1 segundo. |
| RNF2 | El sistema debe permitir agregar nuevas operaciones fácilmente. |
| RNF3 | El sistema debe validar entradas numéricas y opciones del menú. |
| RNF4 | El sistema debe manejar errores como división entre cero o entradas inválidas. |
| RNF5 | El sistema debe tener un diseño modular para facilitar mantenimiento. |

---

## Prioridad de atributos de calidad

Prioridad | Atributo de Calidad | Justificación
-- | -- | --
Alta | Rendimiento | Las operaciones deben ejecutarse rápidamente (< 1 segundo).
Alta | Mantenibilidad | Se debe poder modificar o agregar operaciones fácilmente.
Media | Usabilidad | El sistema debe ser sencillo y claro para cualquier usuario.
Media | Portabilidad | Debe ejecutarse en cualquier sistema con Python instalado.
Media | Fiabilidad | Manejo correcto de errores y entradas inválidas.

---

## Definición de ASR'S


ID | ASR
-- | --
ASR1 | El sistema debe realizar operaciones sin operadores aritméticos.
ASR2 | El sistema debe permitir añadir nuevas operaciones sin alterar las existentes.
ASR3 | El sistema debe validar y controlar errores en la interacción con el usuario.

---

## Escenarios de Calidad

### Atributo: Rendimiento (Latencia)

| ID | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida de la Respuesta |
|----|--------|----------|-----------|-----------|-----------|-----------------------|
| SC1 | Usuario solicitando una operación. | El usuario selecciona una operación y proporciona los números. | Módulo de cálculo. | Programa en ejecución local. | El sistema debe mostrar el resultado de la operación. | El resultado debe mostrarse en menos de 1 segundo. |
| SC2 | Usuario realizando múltiples operaciones. | El usuario realiza varias operaciones de manera continua. | Módulo de cálculo. | Programa en ejecución local. | El sistema debe responder de forma inmediata a cada operación. | Todas las operaciones deben ejecutarse en menos de 1 segundo cada una. |



### Atributo: Mantenibilidad

| ID | Fuente | Desarrollador. | Estímulo | Artefacto | Ambiente | Respuesta | Medida de la Respuesta |
|----|--------|----------------|----------|-----------|-----------|-----------|-----------------------|
| SC3 | Desarrollador modificando el código. | Se necesita agregar una nueva operación (ejemplo: potencia). | Módulo de operaciones. | Ambiente de desarrollo. | El sistema debe permitir la adición sin afectar operaciones existentes. | La nueva operación debe integrarse correctamente sin modificar las existentes. | La nueva operación debe integrarse en menos de 15 minutos y sin modificar el código de las operaciones previas. |
| SC4 | Desarrollador corrigiendo un error. | Se detecta un error en una operación existente. | Módulo de operaciones. | Ambiente de desarrollo. | El sistema debe facilitar la localización y corrección del error. | El código debe permitir corregir el error sin generar fallos en otras funciones. | El error debe poder ser identificado y corregido en menos de 15 minutos, sin que afecte otras operaciones. |
---

### Atributo: Usabilidad

| ID | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida de la Respuesta |
|----|--------|----------|-----------|-----------|-----------|-----------------------|
| SC5 | Usuario ingresando datos inválidos. | El usuario ingresa letras o caracteres no numéricos. | Módulo de entrada de datos. | Programa en ejecución local. | El sistema debe mostrar un mensaje de error y solicitar la información de nuevo. | El sistema no debe finalizar, y debe guiar al usuario para reingresar el dato. |
| SC6 | Usuario interactuando con el menú. | El usuario selecciona opciones desde el menú principal. | Módulo de interfaz. | Programa en ejecución local. | El sistema debe mostrar las opciones de forma clara y comprensible. | El usuario debe poder navegar sin dificultades ni confusiones. |

---

## Justificación de Decisiones Arquitectónicas

###  Principios utilizados:
- **Modularidad:** Cada operación matemática se implementa en funciones separadas.
- **Flexibilidad:** Se permite la adición de nuevas operaciones sin modificar el código base.
- **Simplicidad:** Se mantiene una interfaz en línea de comandos fácil de usar.
- **Manejo de errores:** Validaciones para evitar entradas incorrectas.
- **Eficiencia:** Todas las operaciones deben ejecutarse en menos de 1 segundo.

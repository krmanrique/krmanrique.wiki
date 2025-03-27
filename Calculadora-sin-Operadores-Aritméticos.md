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


## Plan de pruebas unitarias para cada operación

# Plan de Pruebas Unitarias

Este documento describe las pruebas unitarias diseñadas para verificar el correcto funcionamiento de cada una de las funciones implementadas en el programa.

---

## 1. Pruebas para la función suma(a, b)

### Casos de prueba
1. *Caso base:* suma(2, 3)  
   - *Entrada:* a = 2, b = 3  
   - *Salida esperada:* 5  

2. *Valores cero:* suma(0, 0)  
   - *Entrada:* a = 0, b = 0  
   - *Salida esperada:* 0  

3. *Un número negativo:* suma(-1, 4)  
   - *Entrada:* a = -1, b = 4  
   - *Salida esperada:* La función debería manejar o rechazar entradas negativas, según su diseño.  

4. *Números grandes:* suma(1000, 1000)  
   - *Entrada:* a = 1000, b = 1000  
   - *Salida esperada:* 2000  

---

## 2. Pruebas para la función resta(a, b)

### Casos de prueba
1. *Caso base:* resta(5, 3)  
   - *Entrada:* a = 5, b = 3  
   - *Salida esperada:* 2  

2. *Valores iguales:* resta(4, 4)  
   - *Entrada:* a = 4, b = 4  
   - *Salida esperada:* 0  

3. *Resultado negativo:* resta(2, 5)  
   - *Entrada:* a = 2, b = 5  
   - *Salida esperada:* -3 (según el manejo actual de la función, retorna como texto).  

4. *Valores cero:* resta(0, 5)  
   - *Entrada:* a = 0, b = 5  
   - *Salida esperada:* -5  

---

## 3. Pruebas para la función multiplicacion(a, b)

### Casos de prueba
1. *Caso base:* multiplicacion(3, 2)  
   - *Entrada:* a = 3, b = 2  
   - *Salida esperada:* 6  

2. *Un valor cero:* multiplicacion(0, 5)  
   - *Entrada:* a = 0, b = 5  
   - *Salida esperada:* 0  

3. *Ambos valores cero:* multiplicacion(0, 0)  
   - *Entrada:* a = 0, b = 0  
   - *Salida esperada:* 0  

4. *Un valor negativo:* multiplicacion(-2, 3)  
   - *Entrada:* a = -2, b = 3  
   - *Salida esperada:* La función debería rechazar o manejar negativos.  

---

## 4. Pruebas para la función division(dividendo, divisor)

### Casos de prueba
1. *Caso base:* division(6, 3)  
   - *Entrada:* dividendo = 6, divisor = 3  
   - *Salida esperada:* 2  

2. *División entre cero:* division(5, 0)  
   - *Entrada:* dividendo = 5, divisor = 0  
   - *Salida esperada:* "Error: División por cero no está definida."  

3. *División negativa:* division(-6, 3)  
   - *Entrada:* dividendo = -6, divisor = 3  
   - *Salida esperada:* -2  

4. *Ambos valores negativos:* division(-6, -3)  
   - *Entrada:* dividendo = -6, divisor = -3  
   - *Salida esperada:* 2  

5. *Resultado decimal:* division(7, 3)  
   - *Entrada:* dividendo = 7, divisor = 3  
   - *Salida esperada:* La función solo devuelve el cociente entero, así que el resultado esperado es 2.  

---

## 5. Pruebas para el menú (menu())

### Casos de prueba
1. *Entrada válida:*  
   - Seleccionar una operación (e.g., opción 1, 2, 3, o 4) y proporcionar números válidos.  
   - *Salida esperada:* El programa debe ejecutar la operación seleccionada y mostrar el resultado.  

2. *Opción inválida:*  
   - *Entrada:* Ingresar una opción no válida (e.g., 7).  
   - *Salida esperada:* Mostrar "Opción inválida, intenta de nuevo."  

3. *Salida del programa:*  
   - *Entrada:* Seleccionar la opción 5.  
   - *Salida esperada:* El programa termina con el mensaje "Saliendo del programa...".  

---

*Notas adicionales:*
- Las pruebas deben implementarse utilizando un framework como unittest o pytest.
- Se recomienda revisar el manejo de números negativos y optimizar las funciones que generan listas si no es necesario para el propósito del programa.

---

## Codigo

from collections import deque

def suma(a,b):
    
    lista1=[]
    for _ in range(a):
        lista1.append(4)
    
    for _ in range(b):
        lista1.append(4)
    
    return len(lista1)

def resta(a,b):
    lista2=[]
    listanegativa= []
    for _ in range(a):
        lista2.append(4)
    
    for _ in range(b):
        if len(lista2) != 0:
            lista2.remove(4)
        else:
            listanegativa.append(1)
    
    if len(listanegativa) != 0:
        return print(f"-" + str(len(listanegativa)))
    else:
        return len(lista2)


def multiplicacion(a,b):
    lista3 = []
    
    for _ in range(a):
        for _ in range(b):
            lista3.append("kevin es gay")
          
    return len(lista3)



def division(dividendo, divisor):
    if divisor == 0:
        return "Error: División por cero no está definida."
    
    # Determinar el signo del resultado
    signo = -1 if (dividendo < 0) ^ (divisor < 0) else 1
    
    # Trabajar con valores absolutos
    dividendo = abs(dividendo)
    divisor = abs(divisor)
    
    cociente = 0
    
    # Restas sucesivas
    while dividendo >= divisor:
        dividendo -= divisor
        cociente += 1
    
    # Aplicar el signo al resultado
    return signo * cociente



def menu():
    while True:
        print('Seleccione la operación a realizar (suma, resta, multiplicación, división)')
        print("1. Suma")
        print("2. Resta")
        print("3. Multiplicación")
        print("4. División")
        print("5. Salir")
        
        opcion = int(input("Elige una opción: "))
        if opcion == "5":
            print("Saliendo del programa...")
            break

        a = int(input("Ingresa el primer número: "))
        b = int(input("Ingresa el segundo número: "))

        if opcion == "1":
            print(f"Resultado de la suma: {suma(a, b)}")
        elif opcion == "2":
            print(f"Resultado de la resta: {resta(a, b)}")
        elif opcion == "3":
            print(f"Resultado de la multiplicación: {multiplicacion(a, b)}")
        elif opcion == "4":
            print(f"Resultado de la división: {division(a, b)}")
        else:
            print("Opción inválida, intenta de nuevo.")

menu()

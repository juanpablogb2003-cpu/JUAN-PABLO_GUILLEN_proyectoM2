# JUAN-PABLO_GUILLEN_proyectoM2
# Programas en Python: Validación de palabras y ubicación de puntos en el plano cartesiano

## Descripción

Este proyecto contiene dos programas desarrollados en **Python** que permiten resolver problemas mediante estructuras de decisión (`if`, `elif` y `else`).

Los programas incluidos son:

1. **Identificador de longitud de palabra**
2. **Identificador de cuadrante de un punto**

---

# Programa 1: Identificador de longitud de palabra

## Descripción

Este programa permite al usuario ingresar una palabra y determina si la cantidad de letras se encuentra dentro del rango permitido.

La palabra correcta debe contener entre **4 y 8 letras**.

## Funcionamiento

El programa realiza las siguientes acciones:

- Solicita al usuario ingresar una palabra mediante un input.
- Calcula la cantidad de letras mediante la función `len()`.
- Evalúa la longitud de la palabra mediante el uso de los condicionales.
  - Si tiene entre 4 y 8 letras, muestra un mensaje indicando que la palabra es correcta.
  - Si tiene menos de 4 letras, indica cuántas letras hacen falta.
  - Si tiene más de 8 letras, indica cuántas letras sobran.


---

# Programa 2: Identificador de cuadrante

## Descripción

Este programa permite ingresar las coordenadas de un punto en el plano cartesiano y determina en qué cuadrante se encuentra.

El programa valida que ninguna coordenada sea igual a cero, ya que los puntos ubicados sobre los ejes no pertenecen a ningún cuadrante.

## Funcionamiento

El programa realiza las siguientes acciones:

- Solicita al usuario ingresar los valores de X y Y mediante input.
- Verifica que ninguna coordenada sea igual a cero mediante los condicionales y operadores lógicos.
- Determina el cuadrante correspondiente:

| Cuadrante | Coordenadas |
|-----------|-------------|
| I | X positiva, Y positiva (+, +) |
| II | X negativa, Y positiva (-, +) |
| III | X negativa, Y negativa (-, -) |
| IV | X positiva, Y negativa (+, -) |

# Reflexiones.
A lo largo de estos dos meses, he puesto en practica los nuevos conocimientos de Python y todo lo que rodea un programador como el GITHUB, entre otros. También que he aprendido mediante los desafios semanales, siendo pruebas que me ayuda a comprender mejor la programación en Python.

### Palabra correcta

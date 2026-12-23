# 🎮 C Piscine · C 01 — Punteros y arrays

[![Piscina](https://img.shields.io/badge/🗓️_Piscina-42-1f6feb)](../../README.md)
[![Módulo](https://img.shields.io/badge/📦_C_01-Punteros-2ea44f)](./)
[![Lenguaje](https://img.shields.io/badge/🛠️_C-98-orange)](./)

---

## 🧭 Índice

1. [🌟 Introducción](#-introducción)
2. [📸 Ejecución real](#-ejecución-real)
3. [🎯 Objetivos](#-objetivos)
4. [📄 Ejercicios](#-ejercicios)
5. [🧪 Verificación](#-verificación)
6. [📚 Recursos](#-recursos)

---

## 🌟 Introducción

Este módulo trabaja **punteros y arrays**: direcciones de memoria, paso de parámetros por referencia y operaciones sobre arrays de enteros. 🧠

Es el momento en que "la caja con un valor" deja de ser suficiente: ahora el código **guarda direcciones** (`&`) y **desreferencia** (`*`).

## 🎯 Objetivos

- 🎯 Entender `&` (dirección) y `*` (desreferencia).
- 🔗 Pasar **por referencia** para modificar el original.
- 🧮 Operar sobre **arrays de ints** (invertir, ordenar).
- 🔟 Manejar punteros a punteros (`ft_ultimate_ft`).

## 📄 Ejercicios

| # | Ejercicio | Enlace |
|---|---|---|
| ex00 | `ft_ft` · asigna 42 a un `int*` | [ver](./ex00/ft_ft.c) |
| ex01 | `ft_ultimate_ft` · asigna 42 a un `int*******` | [ver](./ex01/ft_ultimate_ft.c) |
| ex02 | `ft_swap` · intercambia dos enteros | [ver](./ex02/ft_swap.c) |
| ex03 | `ft_div_mod` · cociente y resto por punteros | [ver](./ex03/ft_div_mod.c) |
| ex04 | `ft_ultimate_div_mod` · reemplaza con div y mod | [ver](./ex04/ft_ultimate_div_mod.c) |
| ex05 | `ft_putstr` · imprime una cadena | [ver](./ex05/ft_putstr.c) |
| ex06 | `ft_strlen` · longitud de una cadena | [ver](./ex06/ft_strlen.c) |
| ex07 | `ft_rev_int_tab` · invierte un array de ints | [ver](./ex07/ft_rev_int_tab.c) |
| ex08 | `ft_sort_int_tab` · ordena ascendente | [ver](./ex08/ft_sort_int_tab.c) |

## 📸 Ejecución real

Captura de terminal real: cada ejercicio compilado con un `main` de prueba propio y ejecutado (los ficheros `.c` de la piscina no incluyen `main`; la Moulinette inyecta el suyo al corregir).

<p align="center"><img src="./assets/ejecucion.png" alt="Captura de terminal ejecutando los ejercicios"></p>

**Cómo reproducirla:**

```bash
# Los .c de la piscina NO traen main (lo pone la Moulinette al evaluar).
# Patrón por ejercicio: un main de prueba que declara la función y la llama.
# Ejemplo mínimo (sirve para cualquier ex cambiando prototipo y fichero):
cat > main_prueba.c <<'EOF'
#include <stdio.h>
void ft_swap(int *a, int *b);
int main(void){ int a=3,b=9; ft_swap(&a,&b); printf("%d %d\n",a,b); return 0; }
EOF
cc -Wall -Wextra -Werror -o test_ej main_prueba.c ex02/ft_swap.c
./test_ej
```

**Qué mirar en la captura:**

- **ex01:** `ft_ultimate_ft` recibe un `int ********` y asigna 42 a través de 8 niveles de punteros.
- **ex03/ex04:** `10 / 3 = 3` con resto `1`, tanto por punteros separados como con la versión «ultimate».
- **ex07/ex08:** inversión y ordenación ascendente de arrays in-place.

> 💡 Igual que en C 00, cada ejercicio se compila solo con su `main` de prueba para evitar símbolos duplicados entre ejercicios.

---

## 🧪 Verificación

| Herramienta | Comandos |
|---|---|
| **Moulinette + peers** | Corrección automática y entre compañeros |
| **norminette** | `norminette *.c` |
| **Compilación** | `cc -Wall -Wextra -Werror` + `main` de prueba |

💡 Puntos clave:
- ➗ `ft_div_mod` usa la **aritmética entera con punteros** (el resultado debe quedar en *div* y *mod*).
- 🔄 `ft_rev_int_tab` se prueba con arrays de **longitud par e impar** (y de tamaño 1).
- 📶 Los `main` de prueba suelen pasar arrays por referencia y comprobar que el **array original cambió**.

## 📚 Recursos

- [Piscine 42 — Índice](../../README.md)
- [C punteros (tutorial)](https://www.geeksforgeeks.org/c-pointer-basics/)
- [La Norma de 42](https://github.com/42Paris/norminette)
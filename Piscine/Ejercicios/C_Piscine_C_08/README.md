# 🎮 C Piscine · C 08 — Headers y macros

[![Piscina](https://img.shields.io/badge/🗓️_Piscina-42-1f6feb)](../../README.md)
[![Módulo](https://img.shields.io/badge/📦_C_08-Preprocesador-2ea44f)](./)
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

Módulo de **archivos de cabecera** y **macros** (`#define`): cómo organizar prototipos, definir constantes y escribir código con el **preprocesador**. 🧩

Es la base de los `.h` que usarás en todo el Cursus (los `ft_*.h` de cada proyecto).

## 🎯 Objetivos

- 📁 Crear headers con **prototipos** e include guards.
- 🔤 Definir **macros con parámetros** (`ABS`, `EVEN`).
- 💡 Escribir un tipo booleano propio (`TRUE`/`FALSE`/`t_bool`).

## 📄 Ejercicios

| # | Ejercicio | Enlace |
|---|---|---|
| ex00 | `ft.h` · prototipos de funciones básicas | [ver](./ex00/ft.h) |
| ex01 | `ft_boolean.h` · tipo booleano con TRUE/FALSE | [ver](./ex01/ft_boolean.h) |
| ex02 | `ft_abs.h` · macro de valor absoluto | [ver](./ex02/ft_abs.h) |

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
#include "ex02/ft_abs.h"
int main(void){ printf("%d\n", ABS(-42)); return 0; }
EOF
cc -Wall -Wextra -Werror -o test_ej main_prueba.c ex02/ft_abs.h
./test_ej
```

**Qué mirar en la captura:**

- **ex02 (`ft_abs.h`):** la macro `ABS(-42)` vale `42` y `ABS(7)` vale `7` (con paréntesis en la definición para no romper precedencias).
- **ex01 (`ft_boolean.h`):** `EVEN(4)` es `TRUE` (1) y `EVEN(7)` es `FALSE` (0); se imprimen también `EVEN_MSG` y `ODD_MSG`.
- **ex00 (`ft.h`):** la captura solo demuestra que la cabecera se incluye y compila: en este repo ex00 es solo declaraciones, sin ficheros `.c` de implementación.

> ⚠️ `ft_boolean.h` declara `int main(int argc, char **argv);` (lo exige el enunciado): cualquier programa que la incluya debe definir `main` con esa firma, no `main(void)`.

---

## 🧪 Verificación

| Herramienta | Comandos |
|---|---|
| **Moulinette + peers** | Corrección automática y entre compañeros |
| **norminette** | `norminette *.c *.h` |
| **Compilación** | `cc -Wall -Wextra -Werror` con un `.c` que incluya el header |

💡 VIP:
- 🧪 `ft_boolean.h` define `#define TRUE 1`, `#define FALSE 0`, `#define EVEN(nbr) (nbr % 2 == 0)` y `typedef int t_bool;`, y un `#define EVEN_MSG` / `#define ODD_MSG`.
- ✖️ `ft_abs.h` → `#define ABS(Value) (Value < 0 ? -Value : Value)` — el evaluador prueba `ABS(-5)` y `ABS(5)`.
- 🧬 Los headers deben servir **solo con `#include` directo** (los prototipos apuntan a funciones ya definidas en otro `.c`).

## 📚 Recursos

- [Piscine 42 — Índice](../../README.md)
- [Preprocesador y macros en C](https://www.geeksforgeeks.org/cc-preprocessors/)
- [La Norma de 42](https://github.com/42Paris/norminette)
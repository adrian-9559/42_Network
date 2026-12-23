# 🎮 C Piscine · C 05 — Matemáticas y recursividad

[![Piscina](https://img.shields.io/badge/🗓️_Piscina-42-1f6feb)](../../README.md)
[![Módulo](https://img.shields.io/badge/📦_C_05-Recursividad-2ea44f)](./)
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

Módulo de **matemáticas y recursividad**: factorials, potencias, **Fibonacci**, raíces cuadradas enteras y números primos. 🧮

Aquí se entrena el **pensamiento algorítmico**: traducir una fórmula matemática a código, tanto **iterativo** como **recursivo**.

## 🎯 Objetivos

- 🔁 Implementar lo mismo de forma **iterativa y recursiva** (factorial, potencias).
- 🔢 Series y sucesiones (Fibonacci).
- √ Raíz cuadrada **entera** sin float.
- 🧬 Comprobar/detectar números primos (divisibilidad).

## 📄 Ejercicios

| # | Ejercicio | Enlace |
|---|---|---|
| ex00 | `ft_iterative_factorial` | [ver](./ex00/ft_iterative_factorial.c) |
| ex01 | `ft_recursive_factorial` | [ver](./ex01/ft_recursive_factorial.c) |
| ex02 | `ft_iterative_power` | [ver](./ex02/ft_iterative_power.c) |
| ex03 | `ft_recursive_power` | [ver](./ex03/ft_recursive_power.c) |
| ex04 | `ft_fibonacci` · n-ésimo núm. Fibonacci | [ver](./ex04/ft_fibonacci.c) |
| ex05 | `ft_sqrt` · raíz entera | [ver](./ex05/ft_sqrt.c) |
| ex06 | `ft_is_prime` · ¿primo? | [ver](./ex06/ft_is_prime.c) |
| ex07 | `ft_find_next_prime` · siguiente primo | [ver](./ex07/ft_find_next_prime.c) |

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
int ft_sqrt(int n);
int main(void){ printf("%d\n", ft_sqrt(27)); return 0; }
EOF
cc -Wall -Wextra -Werror -o test_ej main_prueba.c ex05/ft_sqrt.c
./test_ej
```

**Qué mirar en la captura:**

- **ex00/ex01:** factorial iterativo y recursivo coinciden: `5! = 120`.
- **ex02/ex03:** `2^10 = 1024` por ambos métodos.
- **ex04:** `ft_fibonacci(10) = 55`.
- **ex05:** `ft_sqrt(27) = 5` (raíz entera por defecto) y `ft_sqrt(-4) = 0` para negativos.
- **ex06/ex07:** `29` es primo, `30` no; el siguiente primo tras 28 es 29.

> 💡 `ft_is_prime` y `ft_find_next_prime` comparten la prueba de primalidad: `find_next_prime` suma 1 hasta dar con un primo.

---

## 🧪 Verificación

| Herramienta | Comandos |
|---|---|
| **Moulinette + peers** | Corrección automática y entre compañeros |
| **norminette** | `norminette *.c` |
| **Compilación** | `cc -Wall -Wextra -Werror` |

💡 VIP:
- ❌ Valores de retorno en casos inválidos: factorial/potencia de **negativos → 0**; `ft_fibonacci(0) = 0`, `fib(1) = 1`, **negativo → -1**; `ft_sqrt` de no cuadrado perfecto → **0**.
- 🧠 `ft_find_next_prime` llama a `ft_is_prime` en bucle; en `INT_MAX` no hay siguiente primo → cuidado en evaluación con rangos grandes (usa `unsigned`/`long` internamente).

## 📚 Recursos

- [Piscine 42 — Índice](../../README.md)
- [Sucesión de Fibonacci (Wikipedia)](https://es.wikipedia.org/wiki/Sucesi%C3%B3n_de_Fibonacci)
- [La Norma de 42](https://github.com/42Paris/norminette)
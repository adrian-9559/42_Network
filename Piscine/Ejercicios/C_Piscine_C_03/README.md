# 🎮 C Piscine · C 03 — Comparación y concatenación

[![Piscina](https://img.shields.io/badge/🗓️_Piscina-42-1f6feb)](../../README.md)
[![Módulo](https://img.shields.io/badge/📦_C_03-Strings-avanzado-2ea44f)](./)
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

Módulo centrado en **comparar y concatenar** cadenas de forma segura. Como las anteriores, son funciones de la libc reimplementadas a mano. 🔀

La estrella aquí es `ft_strlcat`, la función **más traicionera** de todo C… 😈

## 🎯 Objetivos

- ⚖️ Comparar cadenas y subcadenas (`strcmp`, `strncmp`).
- ➕ Concatenar de forma segura (`strcat`, `strncat`, `strlcat`).
- 🔍 Buscar una subcadena dentro de otra (`strstr`).

## 📄 Ejercicios

| # | Ejercicio | Enlace |
|---|---|---|
| ex00 | `ft_strcmp` · compare dos cadenas | [ver](./ex00/ft_strcmp.c) |
| ex01 | `ft_strncmp` · compare hasta n | [ver](./ex01/ft_strncmp.c) |
| ex02 | `ft_strcat` · concatena al final | [ver](./ex02/ft_strcat.c) |
| ex03 | `ft_strncat` · concatena hasta n | [ver](./ex03/ft_strncat.c) |
| ex04 | `ft_strstr` · busca subcadena | [ver](./ex04/ft_strstr.c) |
| ex05 | `ft_strlcat` · concatena con límite seguro | [ver](./ex05/ft_strlcat.c) |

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
char *ft_strstr(char *s, char *to_find);
int main(void){ printf("%s\n", ft_strstr("hola 42 Madrid","42")); return 0; }
EOF
cc -Wall -Wextra -Werror -o test_ej main_prueba.c ex04/ft_strstr.c
./test_ej
```

**Qué mirar en la captura:**

- **ex00/ex01:** `ft_strcmp("abc","abd") = -1` (diferencia entre bytes); `ft_strncmp(...,3) = 0` porque solo compara 3 caracteres.
- **ex04:** `ft_strstr("hola 42 Madrid", "42")` devuelve el puntero a la subcadena: `42 Madrid`.
- **ex05:** `ft_strlcat` concatena respetando el tamaño total (10) y devuelve la longitud intentada.

> 💡 Un `ft_strstr` que devuelve `NULL` significa «subcadena no encontrada» (aquí sí se encuentra).

---

## 🧪 Verificación

| Herramienta | Comandos |
|---|---|
| **Moulinette + peers** | Corrección automática y entre compañeros |
| **norminette** | `norminette *.c` |
| **Compilación** | `cc -Wall -Wextra -Werror` |

💡 VIP:
- 📏 `ft_strcmp` devuelve la **diferencia** de los primeros bytes distintos (comportamiento de libc, no solo 1/-1).
- 🔎 `ft_strstr` con **subcadena vacía** debe devolver la cadena original; si no existe → `NULL`.
- ⚠️ `ft_strlcat`: el valor devuelto es `len(dst) + len(src)` **antes** de truncar. Y el `\0` solo se escribe si `size > len(dst)`.

## 📚 Recursos

- [Piscine 42 — Índice](../../README.md)
- [man strlcat(3)](https://man7.org/linux/man-pages/man3/strlcat.3bsd.html)
- [La Norma de 42](https://github.com/42Paris/norminette)
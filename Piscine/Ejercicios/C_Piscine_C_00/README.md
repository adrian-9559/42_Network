# 🎮 C Piscine · C 00 — Fundamentos de C

[![Piscina](https://img.shields.io/badge/🗓️_Piscina-42-1f6feb)](../../README.md)
[![Módulo](https://img.shields.io/badge/📦_C_00-Primera_semana-1f6feb)](./)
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

Primer contacto con el lenguaje C. 📗 Este módulo trabaja los **fundamentos**: variables, tipos de datos, bucles, la función `write` y la salida estándar.

Es el "¡hola, mundo!" oficial de la piscina: a partir de aquí, **La Norma** y `cc -Wall -Wextra -Werror` te van a acompañar todo el día. 🛡️

## 🎯 Objetivos

- 🖨️ Usar `write()` para imprimir a stdout.
- 🔁 Dominar bucles (`while`) e iteración de caracteres.
- 🧠 Entender `char` como tipo numérico (`'a' + 1 = 'b'`).
- ✍️ Respetar **La Norma** desde el primer ejercicio.

## 📄 Ejercicios

| # | Ejercicio | Enlace |
|---|---|---|
| ex00 | `ft_putchar` · imprime un carácter | [ft_purchar.c](./ex00/ft_purchar.c) |
| ex01 | `ft_print_alphabet` · alfabeto en minúsculas | [ft_print_alphabet.c](./ex01/ft_print_alphabet.c) |
| ex02 | `ft_print_reverse_alphabet` · alfabeto inverso | [ft_print_reverse_alphabet.c](./ex02/ft_print_reverse_alphabet.c) |
| ex03 | `ft_print_numbers` · dígitos del 0 al 9 | [ft_print_numbers.c](./ex03/ft_print_numbers.c) |
| ex04 | `ft_is_negative` · ¿negativo? (N/P) | [ft_is_negative.c](./ex04/ft_is_negative.c) |
| ex05 | `ft_print_comb` · combinaciones de 3 dígitos | [ft_print_comb.c](./ex05/ft_print_comb.c) |
| ex06 | `ft_print_comb2` · combinaciones de 2 números de 2 dígitos | [ft_print_comb2.c](./ex06/ft_print_comb2.c) |
| ex07 | `ft_putnbr` · imprime cualquier entero | [ft_putnbr.c](./ex07/ft_putnbr.c) |

📄 Documentación de cada función (en español): [readmes_de_funciones](./readmes_de_funciones/)

## 📸 Ejecución real

Captura de terminal real: cada ejercicio compilado con un `main` de prueba propio y ejecutado (los ficheros `.c` de la piscina no incluyen `main`; la Moulinette inyecta el suyo al corregir).

<p align="center"><img src="./assets/ejecucion.png" alt="Captura de terminal ejecutando los ejercicios"></p>

**Cómo reproducirla:**

```bash
# Los .c de la piscina NO traen main (lo pone la Moulinette al evaluar).
# Patrón por ejercicio: un main de prueba que declara la función y la llama.
# Ejemplo mínimo (sirve para cualquier ex cambiando prototipo y fichero):
cat > main_prueba.c <<'EOF'
#include <unistd.h>
void ft_print_alphabet(void);
int main(void){ ft_print_alphabet(); write(1,"\n",1); return 0; }
EOF
cc -Wall -Wextra -Werror -o test_ej main_prueba.c ex01/ft_print_alphabet.c
./test_ej
```

**Qué mirar en la captura:**

- Cada `exNN` se compiló por separado con su `main` de prueba: al enlazarlos todos juntos aparecen símbolos duplicados (`ft_putchar` lo define cada ejercicio), igual que cuando la Moulinette los compila uno a uno.
- **ex04:** `ft_is_negative` imprime `N` para negativos y `P` para el resto.
- **ex05/ex06:** las combinaciones son correctas pero muy largas (la de `ft_print_comb2` supera los 34 000 caracteres), por eso se truncan en la captura.
- **ex07:** `ft_putnbr(-2147483648)` imprime el mínimo de `int` sin desbordar (caso borde clásico).

> ⚠️ El fichero de ex00 se llama `ft_purchar.c` (errata histórica del repo, no `ft_putchar.c`).

---

## 🧪 Verificación

| Herramienta | Comandos |
|---|---|
| **Moulinette + peers** | Corrección automática y entre compañeros |
| **norminette** | `norminette *.c` → 0 errores o nota 0 |
| **Compilación** | `cc -Wall -Wextra -Werror` con un `main` de prueba |

💡 VIP: como los ejercicios son **funciones**, en el `main` de prueba se comparan bytes exactos: `ft_print_numbers` debe imprimir exactamente `0123456789`. Y `ft_putnbr(-2147483648)` es el caso borde clásico.

## 📚 Recursos

- [Piscine 42 — Índice](../../README.md)
- [man write(2)](https://man7.org/linux/man-pages/man2/write.2.html)
- [La Norma de 42](https://github.com/42Paris/norminette)
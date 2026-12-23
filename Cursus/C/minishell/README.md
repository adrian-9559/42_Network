# 🎮 minishell — Una shell mínima desde cero

[![Nota](https://img.shields.io/badge/⭐_Nota-100/100-2ea44f)](./)
[![Anillo](https://img.shields.io/badge/🔵_Anillo-4º_Círculo-1f6feb)](../)
[![Lenguaje](https://img.shields.io/badge/🛠️_C-98-orange)](./)

---

## 🧭 Índice

1. [🌟 Introducción](#-introducción)
2. [📸 Ejecución real](#-ejecución-real)
3. [🎯 Objetivos](#-objetivos)
4. [📄 Enunciado](#-enunciado)
5. [🏗️ Estructura](#️-estructura)
6. [🛠️ Compilación](#️-compilación)
7. [🚀 Uso y ejemplos](#-uso-y-ejemplos)
8. [🧪 Testers y verificación](#-testers-y-verificación)
9. [✅ Nota](#-nota)
10. [📚 Recursos](#-recursos)

---

## 🌟 Introducción

**minishell** es el proyecto más completo hasta el momento: crearás una **shell funcional** que interprete y ejecute comandos, como una versión reducida de `bash`. 🐚

Parte de TinyShell (de Aníbal Ibaceta 🐚), escribe el bucle **leer → parsear → ejecutar** y gestiona procesos, redirecciones y variables de entorno. Es el proyecto donde **reutilizas todo lo aprendido**: memoria, procesos, tokens, libc… integrado en un solo binario.

## 🎯 Objetivos

- ⌨️ Leer e interpretar la entrada del usuario en un **intérprete interactivo**.
- 🧠 Construir un **parser/tokenizador** de comandos y operadores.
- 🔀 Lanzar procesos con `fork()`, `execve()` y gestionar `$PATH`.
- 📤 Redirecciones y **pipes** (`>`, `>>`, `<`, `<<`, `|`).
- 🌡️ Variables de entorno y `$?` (último status).
- 🔢 Builtins sin fork: `cd`, `export`, `unset`, `env`, `echo`, `pwd`, `exit`.

## 📄 Enunciado

Tu shell debe gestionar:

- 🔡 **Prompt** propio y bucle lector.
- #️⃣ Comandos con **argumentos** (path absoluto o relativo vía `$PATH`).
- 📌 **Quoting**: manejar comillas simples `'…'`, dobles `"…"`, y caracteres especiales (`\`, `;`, `$`).
- 💭 **`$`** para expandir variables de entorno (`$USER`).
- 🧵 **Signals**: `Ctrl-C`, `Ctrl-D`, `Ctrl-\` con el comportamiento de `bash`.
- 🔴 Redirecciones: `> >> < <<` (heredoc).
- 🚰 **Pipes** `|` que encadenen comandos.
- ⚙️ **`$?`** para conocer el código de salida del último comando.
- ⛔ Builtins (sin fork): `echo`, `cd`, `pwd`, `export`, `unset`, `env`, `exit`.

## 🏗️ Estructura

```
minishell/
├── Makefile                # all y bonus (minishell / minishell_bonus), clean, fclean, re
├── libs/
│   └── libft/              # Libft propia reutilizada (incluye get_next_line)
└── src/
    ├── mandatory/          # Versión obligatoria: main.c + ft_minishell.c
    │   ├── includes/       # minishell.h + macros / tipos / prototipos
    │   ├── assets/welcome.txt
    │   └── utils/          # builtins, env, error, execution, expansion,
    │                       # heredoc, input, prompt, redirections, signals,
    │                       # search_file (búsqueda en $PATH), debug
    └── bonus/              # Misma estructura + wildcards y subshells
        ├── includes/
        ├── assets/welcome_bonus.txt
        └── utils/          # … más wildcards/ y ft_execute_subshell_bonus.c
```

> 📁 La organización real es un `utils/` por subsistema espejado entre `mandatory/` y `bonus/`: el bonus no es «otro proyecto», sino la misma shell con utilidades extra (wildcards `*`, subshells `(...)`, operadores `&&`/`||`).

## 🛠️ Compilación

```bash
make          # Compila ./minishell
make fclean   # Limpia el proyecto
```

Requiere la librería **readline** para el prompt (`-lreadline`).

## 🚀 Uso y ejemplos

```bash
./minishell

# Dentro de tu shell:
$ echo hola mundo
hola mundo
$ cd /tmp && pwd
/tmp
$ export MY_VAR=42
$ echo $MY_VAR
42
$ ls -la | grep minishell | wc -l
3
$ cat << EOF
hola
EOF
$ echo $?
0
$ exit
```

- ⚠️ El **comando `export` sin argumentos** imprime las variables «declare».
- 🔌 `Ctrl-D` en prompt vacío sale igual que `bash`.

## 🧪 Testers y verificación

| Herramienta | Instalación | Comandos |
|---|---|---|
| **minishell_tester** (LucasKuhn) | `git clone https://github.com/LucasKuhn/minishell_tester.git` | `cd minishell_tester && ./tester` |
| **minitester** (mcombeau) | `git clone https://github.com/mcombeau/minitester-minishell-tester.git` | `cd minitester-minishell-tester && ./minitester` |
| **tests/ casero** | 📁 dentro del repo | `bash tests/run.sh` |
| **norminette** | `pip install norminette` | `norminette src/` |
| **valgrind** | parte del sistema | `valgrind --leak-check=full ./minishell` |

💡 Consejos de evaluación:
- Pascua de **quotes/expansión**: `$USER`, `"$USER"`, `'$USER'`.
- **`$?`** justo después de un error y de `Ctrl-C`.
- Redirecciones con permisos **sudo** / archivos inexistentes.
- pipes con `stdin/stdout` intercambiados (ej: `cat | cat | ls`).

## 📸 Ejecución real

Sesión real introducida por `stdin` (en modo tubería la shell no imprime banner ni prompt, que solo aparecen en terminal interactiva): `echo`, `pwd`, `export` + expansión `$VAR`, comillas dobles con `$USER` y un pipe con `tr`.

<p align="center"><img src="./assets/ejecucion.png" alt="Captura de una sesión real de minishell por stdin"></p>

**Cómo reproducirla:**

```bash
make                                    # requiere readline (macOS: brew install readline)
printf 'echo hola mundo\npwd\nexport TEST_VAR=42\necho $TEST_VAR\nexit\n' | ./minishell
```

**Qué mirar en la captura:**

- `export TEST_VAR=42` + `echo $TEST_VAR` imprimen `42`: las variables viven en el entorno **de la shell** (sin fork).
- `echo "auto $USER test"` expande la variable dentro de comillas dobles (`auto adrian_9559 test` en esta máquina).
- El pipe `echo hola mundo | tr a-z A-Z` imprime `HOLA MUNDO`: hay fork por comando externo y el pipe conecta sus descriptores.

> ⌨️ En terminal interactiva (`./minishell` a mano) sí verás el banner ASCII de `welcome.txt` y el prompt `directorio> `. Ctrl-C, Ctrl-D y `<<` heredoc se comportan como en bash.

---

## ✅ Nota

| Resultado | Detalle |
|---|---|
| ⭐ **100/100** | Perfecto |

## 📚 Recursos

- [Subject oficial](https://cdn.intra.42.fr/pdf/pdf/62809/fr.subject.pdf)
- [Cursus C — Índice](../README.md)
- [LucasKuhn · minishell_tester](https://github.com/LucasKuhn/minishell_tester)
- [mcombeau · minitester](https://github.com/mcombeau/minitester-minishell-tester)
- [TinyShell · proyecto base (Aníbal Ibaceta)](https://github.com/Frikardo/TinyShell)
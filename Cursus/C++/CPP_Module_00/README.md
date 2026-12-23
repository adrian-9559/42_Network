# 🎮 CPP Module 00 — Namespaces, clases y streams

[![Nota](https://img.shields.io/badge/⭐_Nota-Aprobado-2ea44f)](./)
[![Módulo](https://img.shields.io/badge/📦_Módulo-00-1f6feb)](../)
[![Lenguaje](https://img.shields.io/badge/🛠️_C++98-00599c)](./)

---

## 🧭 Índice

1. [🌟 Introducción](#-introducción)
2. [📸 Ejecución real](#-ejecución-real)
3. [🎯 Objetivos](#-objetivos)
4. [📄 Ejercicios](#-ejercicios)
5. [🏗️ Estructura](#️-estructura)
6. [🛠️ Compilación](#️-compilación)
7. [🚀 Uso y ejemplos](#-uso-y-ejemplos)
8. [🧪 Verificación](#-verificación)
9. [📚 Recursos](#-recursos)

---

## 🌟 Introducción

Primer contacto con C++. 🔤 Con este módulo entras al mundo de **namespaces**, **clases**, **funciones miembro**, **streams de stdio** y diseño básico de objetos. Todo en C++98 y sin STL.

## 🎯 Objetivos

- 🏷️ Entender **namespaces** y cómo evitar colisiones de nombres.
- 🧱 Crear tus primeras **clases** con métodos y atributos privados.
- 📥 Usar **`std::cin` / `std::cout`** para entrada/salida de forma segura.
- 🧠 Diseñar objetos simples con una interfaz clara (PhoneBook).

## 📄 Ejercicios

### ex00 — 📣 Megaphone
Convierte los argumentos de la línea de comandos a **mayúsculas**: grita como un megáfono.

```bash
./megaphone "shhh" "hello world"
# → SHHH HELLO WORLD
```

### ex01 — 📒 PhoneBook
Tu primera app con estado: una agenda de hasta 8 contactos con **búsqueda por índice**, campos truncados (`width 10`, alineación derecha) y gestión de entrada limpia.

```bash
./phone_book
# Comandos: ADD | SEARCH | EXIT
```

## 🏗️ Estructura

```
CPP_Module_00/
├── ex00/               # Megaphone
│   ├── Makefile
│   ├── megaphone.cpp   # → ./megaphone
├── ex01/               # PhoneBook
│   ├── Makefile
│   ├── PhoneBook.hpp / PhoneBook.cpp
│   ├── Contact.hpp / Contact.cpp
│   └── main.cpp        # → ./phone_book
└── README.md
```

## 🛠️ Compilación

```bash
cd ex00 && make        # c++ -Wall -Wextra -Werror
cd ../ex01 && make
```

## 🚀 Uso y ejemplos

```bash
./megaphone "hola" "mundo"          # HOLA MUNDO
./megaphone                         # * LOUD AND UNBEARABLE FEEDBACK NOISE *

./phone_book
> ADD
> SEARCH         # tabla con índice, nombre, apellido y nickname
> 1              # muestra el contacto completo
> EXIT
```

## 📸 Ejecución real

Cada ejercicio compilado con su `Makefile` (`c++ -Wall -Wextra -Werror -std=c++98`) y ejecutado: el megáfono sin argumentos, con texto, y el PhoneBook con una sesión `ADD → SEARCH → EXIT` alimentada por stdin.

<p align="center"><img src="./assets/ejecucion.png" alt="Captura de terminal con los ejercicios del módulo"></p>

**Cómo reproducirla:**

```bash
cd ex00 && make && ./megaphone "hola" "mundo 42"
cd ../ex01 && make && ./phone_book   # escribe: ADD, datos…, SEARCH, 1, EXIT
```

**Qué mirar en la captura:**

- **ex00 sin argumentos** imprime `* LOUD AND UNBEARABLE FEEDBACK NOISE *`; con argumentos los convierte a mayúsculas **concatenados** (`HOLAMUNDO 42`), tal como pide el enunciado.
- **ex01:** `ADD` guarda el contacto (el teléfono debe ser numérico o repite la pregunta), `SEARCH` lista la tabla con columnas de ancho 10 alineadas a la derecha y el índice `1` muestra la ficha completa.

> 💡 El PhoneBook usa índices 1-based en la tabla: busca con el número que ves en la columna `index`.

---

## 🧪 Verificación

| Herramienta | Comandos |
|---|---|
| **Compilación** | `c++ -Wall -Wextra -Werror -std=c++98` |
| **Pruebas manuales** | `./megaphone ""` · `./phone_book` con entradas vacías, espacios y `CTRL-D` |
| **valgrind** | `valgrind ./phone_book` → sin leaks (Contact objects) |

💡 En este módulo aún no hay **FCO**: las clases son simples. La gestión de memoria es explícita y sencilla.

## 📚 Recursos

- [Índice C++](../README.md)
- [cppreference · iostream](https://en.cppreference.com/w/cpp/io)
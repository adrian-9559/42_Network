# 🎮 CPP Module 07 — Templates (programación genérica)

[![Nota](https://img.shields.io/badge/⭐_Nota-Aprobado-2ea44f)](./)
[![Módulo](https://img.shields.io/badge/📦_Módulo-07-1f6feb)](../)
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

Módulo introductorio a los **templates** de funciones y clases. 🔧 Escribirás código genérico que funciona con cualquier tipo: `swap`, `min`, `max`, una función `iter` y un contenedor `Array` completo (con su FCO y excepciones).

Es la puerta a la **STL**: entender templates aquí es entender cómo funcionan `std::vector`, `std::map`…

## 🎯 Objetivos

- 🔨 Sintaxis de **templates de funciones y clases**.
- 📤 Gestión de **`typename`** múltiples y deducción de tipos.
- 🧱 Implementar una **clase `Array`** genérica con memoria dinámica.
- 🚨 Lanzar **excepciones** desde la clase genérica (`std::out_of_range`).

## 📄 Ejercicios

### ex00 — 🔁 Function templates
`swap`, `min`, `max` genéricos. Aprende a **probar con `::`** para evitar la colisión con `std::min`/`std::max`.

### ex01 — 🔂 Funcion iter
Template que recibe un array, su longitud y una función, y **aplica la función a cada elemento**.

### ex02 — 📦 Array
**Clase template `Array<T>`** con:
- Constructor por defecto y con tamaño `n` (elementos default-inicializados).
- **FCO** (constructor de copia + asignación, **copia profunda**).
- `operator[]` con excepción `std::out_of_range` para índices fuera de límites.
- `size()`.

## 🏗️ Estructura

```
CPP_Module_07/
├── ex00/  → ./whatever       # templates swap/min/max
├── ex01/  → ./Iter           # función template iter
├── ex02/  → ./Array          # clase template Array<T>
└── README.md
```

## 🛠️ Compilación

```bash
cd ex00 && make && ./whatever
cd ../ex01 && make && ./Iter
cd ../ex02 && make && ./Array
```

## 🚀 Uso y ejemplos

```bash
./whatever
# max(2,3) = 3
# min("cadena1","cadena2") = cadena1

./Array
# src[0..4] → copia → dst.size() = 5
# dst[6] → std::out_of_range (excepción capturada)
```

## 📸 Ejecución real

Templates de función y de clase: lo genérico funciona igual para `int`, `char*` o `std::string` sin reescribir nada.

<p align="center"><img src="./assets/ejecucion.png" alt="Captura de terminal con los ejercicios del módulo"></p>

**Cómo reproducirla:**

```bash
cd ex00 && make && ./whatever
cd ../ex01 && make && ./Iter
cd ../ex02 && make && ./Array
```

**Qué mirar en la captura:**

- **ex00:** `swap`, `min` y `max` genéricos (en la captura se evita la colisión con `std::min/max` llamando con `::`).
- **ex01:** `iter` aplica la función a cada elemento del array (p. ej. sumar 1 a cada `int`).
- **ex02:** `Array` copia en profundidad (modificar el original no toca la copia) y al acceder al índice 6 lanza `std::out_of_range`, que el `main` captura e imprime.

> 🧱 Un template en un `.cpp` compilaría a 0: por eso todo vive en los `.hpp` (la instanciación ocurre en el punto de uso).

---

## 🧪 Verificación

| Herramienta | Comandos |
|---|---|
| **Compilación C++98** | `cd exXX && make && c++ -std=c++98` |
| **`std::out_of_range`** | Acceder a índice fuera de rango debe lanzar y capturarse |
| **Copia profunda** | Modificar el array original y verificar que la copia no cambia (valgrind sin double free) |
| **Sin `.cpp`** | Todos los templates en `.hpp` (si hay `.cpp` → 0) |

💡 `Array<int>()` con `n` deja los enteros a **cero** (`T()` default). El corrector suele probar `Array<char>` y `Array<std::string>` también.

## 📚 Recursos

- [Índice C++](../README.md)
- [cppreference · Templates](https://en.cppreference.com/w/cpp/language/templates)
- [cppreference · Template (clases)](https://en.cppreference.com/w/cpp/language/class_template)
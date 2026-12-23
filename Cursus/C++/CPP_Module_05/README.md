# 🎮 CPP Module 05 — Excepciones

[![Nota](https://img.shields.io/badge/⭐_Nota-Aprobado-2ea44f)](./)
[![Módulo](https://img.shields.io/badge/📦_Módulo-05-1f6feb)](../)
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

Módulo de **gestión de errores con excepciones** (`try`/`catch`/`throw`) ambientado en la burocracia de una oficina: **Bureaucrats**, **Forms** y un **Intern** que fabrica formularios. 🏢

Aprenderás a diseñar **jerarquías de excepciones** propias y a lanzarlas desde constructores y setters cuando los valores no son válidos.

## 🎯 Objetivos

- 🎢 Lanzar y capturar excepciones con `throw` / `try` / `catch`.
- 🏗️ Crear **clases de excepción** anidadas (static `GradeTooHighException`, etc.).
- 🧩 Diseñar jerarquías: `Form` base → `AForm` abstracto → formularios concretos.
- 🏭 Implementar la **factoría** de formularios (Intern) con arrays de punteros.

## 📄 Ejercicios

### ex00 — 🪪 Bureaucrat
`Bureaucrat` con un grado `1..150`. Lanza excepciones al intentar incrementar/decrementar fuera de rango.

### ex01 — 📋 Form
Clase `Form`: nombre, target, grado de firma/ejecución y flag `signed`. `beSigned()` lanza si el grado del burócrata es demasiado bajo.

### ex02 — 📄 AForm y formularios concretos
`AForm` **abstracto** con `execute()`. Implementa:
- `ShrubberyCreationForm` → crea `_shrubbery` con arte ASCII 🌲
- `RobotomyRequestForm` → 50% de éxito "robotomizado" 🤖
- `PresidentialPardonForm` → "ha sido indultado por Zafod Beeblebrox" 🏛️

### ex03 — 🏭 Intern
Clase `Intern` con `makeForm("robotomy request", "Bender")` que devuelve el formulario correcto usando un **array de punteros a crear-formularios**.

## 🏗️ Estructura

```
CPP_Module_05/
├── ex00/  → ./Bureaucrat
├── ex01/  → ./Bureaucrat        # Bureaucrat + Form
├── ex02/  → ./newForms          # AForm + 3 formularios concretos
├── ex03/  → ./Intern            # Intern + makeForm
└── README.md
```

## 🛠️ Compilación

```bash
cd ex00 && make && ./Bureaucrat
cd ../ex01 && make && ./Bureaucrat
cd ../ex02 && make && ./newForms
cd ../ex03 && make && ./Intern
```

## 🚀 Uso y ejemplos

```bash
./Bureaucrat
# Try to create a grade 151 bureaucrat →
# Bureaucrat::GradeTooLowException

./Intern
# Intern creates "ShrubberyCreationForm" → forms/_shrubbery
```

## 📸 Ejecución real

La oficina completa: burócratas fuera de rango que lanzan excepciones, formularios que se firman/ejecutan según el grado, y la factoría `Intern`.

<p align="center"><img src="./assets/ejecucion.png" alt="Captura de terminal con los ejercicios del módulo"></p>

**Cómo reproducirla:**

```bash
cd ex00 && make && ./Bureaucrat
cd ../ex02 && make && ./newForms   # crea <target>_shrubbery en el directorio
cd ../ex03 && make && ./Intern
```

**Qué mirar en la captura:**

- **ex00:** crear un burócrata de grado 151 captura `GradeTooLowException` (y el de grado 0, `GradeTooHighException`).
- Firmar o ejecutar con grado insuficiente lanza la excepción correspondiente y deja el formulario sin firmar.
- **ex02:** `ShrubberyCreationForm` escribe el árbol ASCII en un fichero `*_shrubbery`; `RobotomyRequestForm` acierta ~50 % de las veces.
- **ex03:** `Intern::makeForm` fabrica el formulario pedido por nombre y avisa si no existe ninguno así.

> 🏢 Regla de la casa: en 42 el grado **1 es el más alto** y el 150 el más bajo (como los jefes de oficina).

---

## 🧪 Verificación

| Herramienta | Comandos |
|---|---|
| **Compilación C++98** | `cd exXX && make && c++ -std=c++98` |
| **Casos borde** | Grado 0 y 151 → excepción; firmar con grado insuficiente → excepción |
| **Archivos** | `ShrubberyCreationForm` debe crear el archivo `.shrubbery` con el árbol |
| **Intern** | Formulario inexistente → excepción "unknown form" |

## 📚 Recursos

- [Índice C++](../README.md)
- [cppreference · Excepciones](https://en.cppreference.com/w/cpp/language/exceptions)
- [cppreference · try/catch](https://en.cppreference.com/w/cpp/language/try_catch)
# 🎮 CPP Module 03 — Herencia

[![Nota](https://img.shields.io/badge/⭐_Nota-Aprobado-2ea44f)](./)
[![Módulo](https://img.shields.io/badge/📦_Módulo-03-1f6feb)](../)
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

Módulo dedicado a la **herencia**: constructores encadenados, destructores y jerarquías de clases con la familia de robots **ClapTrap**. 🤖

Aprenderás cómo se **construye y destruye** una clase derivada (orden: base → derivada; destrucción: derivada → base) y qué implica **ocultar atributos** de la clase base.

## 🎯 Objetivos

- 🧬 Comprender **herencia simple** y **múltiple** (DiamondTrap).
- 🔗 Encadenar **constructores** (initializer lists que llaman a la base).
- 🎭 **Ocultar** y sobrecargar métodos de la clase base.
- 🧠 Gestionar la **ambigüedad** de la herencia en diamante (`virtual`).

## 📄 Ejercicios

### ex00 — 🤖 ClapTrap
Clase base con `hitPoints`, `energyPoints`, `attackDamage` y métodos `attack()`, `takeDamage()`, `beRepaired()`.

### ex01 — 🛡️ ScavTrap
Clase derivada de ClapTrap con más hp/energía y su `guardGate()`.

### ex02 — 🧨 FragTrap
Otra derivada con `highFivesGuys()`.

### ex03 — 💎 DiamondTrap
Herencia **múltiple** (ScavTrap + FragTrap → DiamondTrap) con `whoAmI()` y nombre propio. Introduce la **herencia virtual** para resolver el diamante.

## 🏗️ Estructura

```
CPP_Module_03/
├── ex00/  → ./ClapTrap
├── ex01/  → ./ScavTrap
├── ex02/  → ./FlagTrap
├── ex03/  → ./DiamondTrap
└── README.md
```

## 🛠️ Compilación

```bash
cd ex00 && make && ./ClapTrap
cd ../ex01 && make && ./ScavTrap
cd ../ex02 && make && ./FlagTrap
cd ../ex03 && make && ./DiamondTrap
```

## 🚀 Uso y ejemplos

```bash
./ClapTrap
# ClapTrap ClapTrap created!
# ClapTrap ClapTrap attacks ...
# ...

./DiamondTrap pitufo
# DiamondTrap pitufo, ¿quién soy? Soy pitufo
```

## 📸 Ejecución real

La jerarquía ClapTrap completa ejecutada: cada `ex` construye su clase (y sus bases) mostrando el orden de construcción/destrucción.

<p align="center"><img src="./assets/ejecucion.png" alt="Captura de terminal con los ejercicios del módulo"></p>

**Cómo reproducirla:**

```bash
cd ex00 && make && ./ClapTrap
cd ../ex03 && make && ./DiamondTrap pitufo
```

**Qué mirar en la captura:**

- **ex00:** `ClapTrap` ataca, recibe daño (bajan los HP), se repara y no puede repararse sin energía.
- **ex01/ex02:** `ScavTrap` y `FragTrap` heredan el comportamiento y añaden `guardGate()` y `highFivesGuys()`.
- **ex03:** `DiamondTrap pitufo` existe como diamante (Scav+Frag) pero conserva su propio nombre: `whoAmI()` responde quién es (y quién es su padre ClapTrap).

> 💎 La herencia virtual hace que el diamante tenga **una sola** subclase `ClapTrap` compartida, no dos.

---

## 🧪 Verificación

| Herramienta | Comandos |
|---|---|
| **Compilación C++98** | `cd exXX && make && c++ -std=c++98` |
| **Mensajes de creación** | Deben imprimirse en el orden base → derivado |
| **Destrucción** | `make clean && valgrind ./ClapTrap` → orden inverso sin leaks |

💡 Atención a:
- 🎭 **Shadowing**: en `DiamondTrap` los atributos de la base quedan "ocultos"; el nombre propio debe gestionarse aparte.
- 🔗 La **herencia virtual** evita la duplicación de la base en el diamante.
- 👷 La **FCO** (compilador) debe estar en todas las clases desde Módulo 02.

## 📚 Recursos

- [Índice C++](../README.md)
- [cppreference · Herencia](https://en.cppreference.com/w/cpp/language/derived_class)
- [cppreference · Herencia virtual](https://en.cppreference.com/w/cpp/language/virtual_base)
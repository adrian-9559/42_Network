# 🎮 philosophers — El problema clásico de la cena de los filósofos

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

**philosophers** introduce la **programación concurrente**: una mesa redonda, `n` filósofos, `n` tenedores y un deadlock esperándote. 🍝

Aquí dejamos de tener un solo hilo: cada filósofo es un **thread** (con `pthread`) que comparte recursos. El reto es evitar **carreras de datos (data races)**, **deadlocks** y **starvation** usando exclusión mutua (`pthread_mutex`).

## 🎯 Objetivos

- 🧵 Crear y sincronizar **threads** con `pthread_create` / `pthread_join`.
- 🔒 Proteger recursos compartidos con **mutex**.
- 🚫 Evitar **data races** y **deadlocks**.
- ⏱️ Bucle "pensar → comer → dormir" con tiempos estrictos.
- 📉 Detección de **muerte** (un filósofo sin comer en `time_to_die` ms).

## 📄 Enunciado

Simula el problema clásico:

```bash
./philo number_of_philosophers time_to_die time_to_eat time_to_sleep [number_of_times_each_philosopher_must_eat]
```

- 🍽️ Cada filósofo coge sus **dos tenedores** (izq. y der.), come, duerme y piensa.
- 💀 Un filósofo **muere** si pasa `time_to_die` ms sin empezar a comer.
- 📊 La salida es el log: `timestamp_in_ms philosopher_number action`.
- `<N>` (argumento opcional): el sim termina cuando **todos** han comido N veces.
- 🧭 El programa debe **terminar limpio** ante la muerte del primero.

## 🏗️ Estructura

```
philosophers/
└── philo/                  # Programa principal (threads + mutexes, sin bonus con procesos)
    ├── Makefile            # all, clean, fclean, re
    ├── main.c              # parseo de argumentos y arranque
    ├── philosophers.h      # Prototipos + structs del estado compartido
    ├── str_error.h         # Mensajes de error centralizados
    └── src/
        ├── ft_philosophers.c       # Orquesta spawn + monitor + destroy
        ├── philosophers/           # rutina, monitor, comer, tenedores, print
        ├── forks/                  # ft_take_forks / ft_put_forks
        ├── mutex/                  # inicialización de mutexes
        ├── thread/                 # creación de hilos
        ├── time/                   # ft_now_ms, ft_ms_sleep (reloj monótono)
        ├── data/                   # construcción y limpieza del estado
        ├── print/                  # salida con colores (ft_putcolor) y errores
        └── utils/                  # ft_atoi / ft_strlen / ft_isdigit propios
```

> 🧵 No existe `philo_bonus/` en este repo: la entrega es la versión con threads de `philo/`; la estructura por subsistemas refleja cómo se repartió el trabajo (forks, mutexes, monitor de muerte…).

## 🛠️ Compilación

```bash
cd philo
make          # Compila ./philo
make fclean   # Limpia el proyecto
```

Usa `cc -Wall -Wextra -Werror -pthread`.

> 🛠️ En macOS el clang actual marcaba `ft_putcolor.c` con `-Wsometimes-uninitialized` (la variable del color podía usarse sin inicializar si el código no era 1–9) y la compilación fallaba con `-Werror`. Quedó inicializada a `RESET`, el valor por defecto correcto, sin cambiar el comportamiento para los colores 1–9.

## 🚀 Uso y ejemplos

```bash
# 5 filósofos, 800ms sin comer → muerte, 200ms comer, 200ms dormir
./philo 5 800 200 200

# Termina cuando cada filósofo ha comido 7 veces
./philo 5 800 200 200 7

# Casos típicos de evaluación
./philo 1 800 200 200          # 1 filósofo debe morir (200ms → toma 1 tenedor)
./philo 4 410 200 200 10       # sin muertes, termina al llegar a 10 comidas
./philo 2 60 60 60             # muerte en 60ms (timings justos → data race)
```

🎨 Visualizador online: [philosophers-visualizer](https://nafuka11.github.io/philosophers-visualizer/)

## 🧪 Testers y verificación

| Herramienta | Instalación | Comandos |
|---|---|---|
| **42-philosophers-tester** (dantonik) | `git clone https://github.com/dantonik/42-philosophers-tester.git` | `cd 42-philosophers-tester && bash run.sh` |
| **LazyPhilosophersTester** (MichelleJiam) | `git clone https://github.com/MichelleJiam/LazyPhilosophersTester.git` | `cd LazyPhilosophersTester && bash run_test.sh` |
| **philosophers-visualizer** | https://nafuka11.github.io/philosophers-visualizer/ | carga tu `philo` para verlo en vivo |
| **valgrind** | parte del sistema | `valgrind --tool=helgrind ./philo 5 800 200 200` · `valgrind --tool=drd` |
| **norminette** | `pip install norminette` | `norminette philo/` |

💡 Consejos clave:
- ⏱️ Los timestamps y "death check" deben usar **monotonic clock** (`gettimeofday` si lo pide el subject).
- 🔒 Una solución sin data races deja al `2 60 60 60` sin muerte prematura.
- 🧹 Terminar sin leaks y sin hilos colgados al detectar la muerte.

## 📸 Ejecución real

Simulación acotada y reproducible: 5 filósofos que terminan en cuanto cada uno ha comido 3 veces (sin usar el argumento opcional, la simulación no termina hasta que uno muere). Salida con colores ANSI de `ft_putcolor` (aquí sin códigos de escape).

<p align="center"><img src="./assets/ejecucion.png" alt="Captura de la simulación de filósofos acotada a 3 comidas"></p>

**Cómo reproducirla:**

```bash
cd philo && make
./philo 5 800 200 200 3
```

**Qué mirar en la captura:**

- Cada línea es `timestamp_ms id acción`: `has taken a fork` → `is eating` → `is sleeping` → `is thinking`.
- Los timestamps de `is eating` avanzan de ~200 en ~200 ms: respetan `time_to_eat`/`time_to_sleep` (200 ms) sin adelantar comidas.
- Ningún filósofo supera los 800 ms sin comer y la simulación **termina sola** al completar las 3 comidas de todos.

> 💡 Prueba también `./philo 1 800 200 200` (un filósofo siempre muere: necesita 2 tenedores y solo hay 1) y `./philo 4 410 200 200 10` (sin muertes).

---

## ✅ Nota

| Resultado | Detalle |
|---|---|
| ⭐ **100/100** | Perfecto |

## 📚 Recursos

- [Subject oficial](https://cdn.intra.42.fr/pdf/pdf/62374/fr.subject.pdf)
- [Cursus C — Índice](../README.md)
- [dantonik · 42-philosophers-tester](https://github.com/dantonik/42-philosophers-tester)
- [MichelleJiam · LazyPhilosophersTester](https://github.com/MichelleJiam/LazyPhilosophersTester)
- [Visualizador interactivo](https://nafuka11.github.io/philosophers-visualizer/)
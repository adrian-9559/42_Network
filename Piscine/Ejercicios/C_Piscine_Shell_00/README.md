# 🎮 C Piscine · Shell 00 — Fundamentos de la línea de comandos

[![Piscina](https://img.shields.io/badge/🗓️_Piscina-42-1f6feb)](../../README.md)
[![Módulo](https://img.shields.io/badge/📦_Shell_00-Shell_básico-2ea44f)](./)
[![Shell](https://img.shields.io/badge/🛠️_bash/sh-3E3E3E)](./)

---

## 🧭 Índice

1. [🌟 Introducción](#-introducción)
2. [📸 Ejecución real](#-ejecución-real)
3. [🎯 Objetivos](#-objetivos)
4. [📄 Enunciado](#-enunciado)
5. [🧪 Verificación](#-verificación)
6. [📚 Recursos](#-recursos)

---

## 🌟 Introducción

Primer módulo de la piscina y **primer contacto con la terminal**. 🐚 Aprenderás los básicos del shell Unix: comandos, **redirecciones**, **permisos** de archivos y creación de directorios, todo sin tocar el ratón.

La **precisión manda**: en shell, «casi igual» es «mal». 🎯

## 🎯 Objetivos

- 💻 Comandos básicos (`ls`, `cd`, `mkdir`, `touch`, `find`…).
- 🔒 **Permisos** `chmod` y gestión de `-rw-r--r--`.
- 📂 Redirecciones y pipes básicos.
- 🧹 Crear el árbol de archivos exacto que exige el subject (ni uno más, ni uno menos).

## 📄 Enunciado

El subject de este módulo se compone de pequeños **retos** (ft_pwd, ft_ls, ft_tar… según versión) que evalúan comandos y el **resultado exacto** en el sistema del evaluador.

📄 Enunciado en español: [es.subject.pdf](./es.subject.pdf)

> ⚠️ En los ejercicios de shell **solo se puede usar `/bin/sh`** y está prohibido añadir archivos fuera de lo especificado.

## 📸 Ejecución real

Shell 00 no produce un único ejecutable: cada ejercicio deja un **artefacto** (fichero, tar o script). La captura lista los artefactos reales de `ex00` a `ex09` y ejecuta `ex08/clean` en un directorio de prueba con ficheros `#temp#` y `backup~` para demostrar qué borra.

<p align="center"><img src="./assets/ejecucion.png" alt="Captura con los artefactos de Shell 00 y la prueba de ex08"></p>

**Cómo reproducirla:**

```bash
for d in ex00 ex01 ex02 ex03 ex04 ex05 ex06 ex07 ex08 ex09; do echo "== $d"; ls -1 $d; done
cat ex04/midLS
sh ex05/git_commit.sh            # git log --format=%H -5 (solo lectura)
tar tf ex01/testShell00.tar
file ex09/ft_magic
# ex08 en un directorio de prueba:
mkdir -p /tmp/prueba && cd /tmp/prueba && touch '#temp#' 'backup~' keep.txt
sh /ruta/al/repo/ex08/clean       # imprime los borrados y deja keep.txt
```

**Qué mirar en la captura:**

- `ex04/midLS` contiene el comando exacto evaluado: `ls -tp ./ --format=comma`.
- `ex05/git_commit.sh` imprime los últimos 5 hashes del repo (es de solo lectura, seguro de ejecutar).
- `ex09/ft_magic` es el fichero de reglas `magic` de 42 (`file` lo reconoce como `string` de configuración).
- **ex08** imprime las rutas que borra (`find ... -delete -print`) y respeta `keep.txt`.

> ⚠️ `midLS` usa `--format=comma`, una opción de GNU `ls` (Linux): en macOS el comando falla porque el `ls` de BSD no la soporta. En el campus (Linux) funciona.

---

## 🧪 Verificación

| Herramienta | Criterio |
|---|---|
| **Moulinette** | Ejecuta los comandos de los `.sh` y compara salida byte a byte |
| **Permisos** | `ls -l` → los ejecutables deben tener `-r-x------` (si los pide el enunciado) |
| **`/bin/sh`** | Los scripts deben correr con `sh`, no con `bash` |
| **Precisión** | Cualquier carácter de más en la salida → fallo |

💡 Consejo: ejecuta `diff` contra los resultados esperados y `chmod +x` donde haga falta **antes** de entregar.

## 📚 Recursos

- [Piscine 42 — Índice](../../README.md)
- [Referencia de comandos Linux](https://explainshell.com/)
- [Guía de permisos chmod](https://www.chmodcommand.com/)
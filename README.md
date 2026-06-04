# Comandos Básicos de Git

Este archivo documenta los comandos esenciales de Git con definiciones y ejemplos de uso.

---

## ¿Qué es Git?

Git es un sistema de control de versiones que permite registrar los cambios en archivos a lo largo del tiempo, facilitando la colaboración y el seguimiento del historial de un proyecto.

---

## Comandos Básicos

| Comando | Definición breve | Ejemplo de uso |
|---|---|---|
| `git --version` | Muestra la versión instalada de Git | `git --version` |
| `git init` | Inicializa un repositorio en la carpeta actual | `git init` |
| `git add` | Agrega cambios al área de preparación (staging) | `git add .` (agrega todos los archivos) |
| `git commit` | Registra los cambios con un mensaje descriptivo | `git commit -m "Primer commit"` |
| `git status` | Muestra el estado del repositorio | `git status` |

---

## Explicación Detallada de Cada Comando

### `git --version`
Muestra la versión de Git instalada en el sistema. Útil para verificar que Git está correctamente instalado.

**Ejemplo:**
```bash
git --version
# Salida esperada: git version 2.x.x
```

---

### `git init`
Inicializa un nuevo repositorio Git vacío en la carpeta actual. Crea una carpeta oculta `.git` que contiene toda la información del repositorio.

**Ejemplo:**
```bash
cd mi_proyecto
git init
# Salida esperada: Initialized empty Git repository in /ruta/mi_proyecto/.git/
```

---

### `git add`
Agrega archivos o cambios al área de preparación (staging area), dejándolos listos para ser confirmados con un commit.

**Ejemplos:**
```bash
git add .               # Agrega TODOS los archivos modificados
git add archivo.txt     # Agrega un archivo específico
git add carpeta/        # Agrega todos los archivos de una carpeta
```

---

### `git commit`
Registra de forma permanente los cambios que están en el área de preparación, junto con un mensaje descriptivo que explica qué se modificó.

**Ejemplo:**
```bash
git commit -m "Primer commit"
git commit -m "Agrega función de inicio de sesión"
```

---

### `git status`
Muestra el estado actual del repositorio: qué archivos han sido modificados, cuáles están en staging y cuáles no están siendo rastreados.

**Ejemplo:**
```bash
git status
# Posible salida:
# On branch main
# Changes to be committed:
#   new file: README.md
```

---

## Flujo Típico de Trabajo

```bash
# 1. Verificar que Git está instalado
git --version

# 2. Inicializar el repositorio (solo la primera vez)
git init

# 3. Agregar todos los archivos al staging
git add .

# 4. Verificar el estado antes de confirmar
git status

# 5. Hacer el commit con un mensaje descriptivo
git commit -m "Primer commit del proyecto"
```

---

## Pasos para Instalar Git

1. Descargar Git desde [https://git-scm.com](https://git-scm.com) según tu sistema operativo.
2. Instalar siguiendo el asistente (en Windows, marcar "Add Git to PATH").
3. Abrir la terminal y verificar con `git --version`.

---

*Tarea: Instalación y uso básico de Git*

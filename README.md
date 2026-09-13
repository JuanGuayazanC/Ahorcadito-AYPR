# 📌 Ahorcadito

> ⚠️ Estado: ***EN DESARROLLO*** Versión académica

Implementación del clásico juego del ahorcado, donde el jugador debe adivinar una palabra secreta letra por letra.

---

## 👥 Autores

CLAUDIA PATRICIA CASTAÑEDA BERMUDEZ  
- LAURA VALENTINA TORRES CÁRDENAS → [laura.torres-c@mail.escuelaing.edu.co](mailto:laura.torres-c@mail.escuelaing.edu.co)  
- [JUAN SEBASTIÁN GUAYAZÁN CLAVIJO](https://github.com/JuanGuayazanC) → [juan.guayazan-c@mail.escuelaing.edu.co](mailto:juan.guayazan-c@mail.escuelaing.edu.co)  

Algoritmos y Programación (ISIS AYPR-62 LEC y AYPR-6201 LAB)  
Decanatura Ingeniería de Sistemas → Centro de Estudios de Fundamentos de Computación  
Ingeniería de Sistemas y Matemáticas  
Escuela Colombiana de Ingeniería Julio Garavito  
2023-2  

---

## 🧠 Índice

* 📌 [Nombre del Proyecto](#-ahorcadito)
* 🚀 [Características](#-características)
* ⚙️ [Tecnologías](#️-tecnologías)
* 📦 [Instalación](#-instalación)
* ▶️ [Uso](#️-uso)
* 🧪 [Pruebas](#-pruebas)
* 📁 [Estructura del Proyecto](#-estructura-del-proyecto)
* 📌 [TODOs / Funcionalidades Futuras](#-todos--funcionalidades-futuras)
* 👥 [Autores](#-autores)
* 📄 [Licencia](#-licencia)

---

## 🚀 Características

* ✅ Implementación del juego clásico del ahorcado.
* ✅ Uso de tipos de datos `list` y `str`.
* ✅ El jugador compite contra el computador.
* ✅ Palabra seleccionada aleatoriamente desde una lista predefinida.
* ✅ Número limitado de intentos para adivinar.
* ✅ Ejercicio para reforzar el uso de funciones y estructuras básicas.
* ✅ Uso de subprogramas

---

## ⚙️ Tecnologías

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

* Lenguaje: `Python 3`
* Entorno recomendado: `IDLE` o cualquier editor que soporte Python.
* Sin librerías externas.

---

## 📦 Instalación y Requisitos

### Clonar el repositorio

```bash
git clone https://github.com/JuanGuayazanC/Ahorcadito-AYPR
```

### Requisitos

* Tener Python 3 instalado.
* Editor de texto o IDE para ejecutar scripts en `.py`.

### Instalación

1. Clona el repositorio.
2. Abre el archivo `.py` principal con tu entorno.
3. Ejecuta el script.

---

## ▶️ Uso

```bash
python Ahorcadito.py
```

1. Al ejecutar el programa, se selecciona aleatoriamente una palabra secreta a partir de la seleccion del archivo que las contiene.
2. El jugador debe ingresar letras para intentar adivinar la palabra.
3. Cada intento incorrecto reduce el número de vidas restantes.
4. El juego finaliza cuando:

   * Se adivina toda la palabra (gana el jugador).
   * Se agotan los intentos (pierde el jugador).

> \[!NOTE]
> El juego se puede reiniciar tras finalizar una partida.

> \[!WARNING]
> Asegúrate de tener un archivo con una palabra por línea, esté en la misma carpeta que el juego o en una ruta accesible.

---

## 🧪 Pruebas

No se incluyeron pruebas automatizadas en esta versión. Las validaciones fueron realizadas manualmente mediante ejecución directa del juego en consola.

Se puede dar uso de  `palabras.txt` como archivo prueba que contiene una serie deejemplo de palabras 

---

## 📁 Estructura del Proyecto

```bash
📦 Ahorcadito-AYPR
 ┣ 📜 Ahorcadito.py    # Código principal del juego
 ┗ 📜 palabras.txt      # Lista de palabras
 ```

---

## 📌 TODOs / Funcionalidades Futuras

* [ ] Implementar puntajes y tabla de récords.
* [ ] Mostrar letras ya usadas.
* [ ] Mejorar interfaz de usuario.
* [ ] Implementar versión con GUI (Tkinter o PyQt).

---

## 📊 Estadísticas del Repositorio

![Lenguaje principal](https://img.shields.io/github/languages/top/JuanGuayazanC/Ahorcadito-AYPR?style=flat-square)
![Tamaño del repositorio](https://img.shields.io/github/repo-size/JuanGuayazanC/Ahorcadito-AYPR?style=flat-square)
![Stars](https://img.shields.io/github/stars/JuanGuayazanC/Ahorcadito-AYPR?style=flat-square)
![Forks](https://img.shields.io/github/forks/JuanGuayazanC/Ahorcadito-AYPR?style=flat-square)
![Issues abiertas](https://img.shields.io/github/issues/JuanGuayazanC/Ahorcadito-AYPR?style=flat-square)

---

## 📄 Licencia

Este proyecto está licenciado bajo propósitos académicos y educativos. Puedes consultar el archivo [LICENSE](./LICENSE) para más información.

---

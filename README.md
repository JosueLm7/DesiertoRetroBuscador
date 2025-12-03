# Desierto Retro Buscador

**Desierto Retro Buscador** es un videojuego 2D desarrollado en Unity, inspirado en los clásicos de exploración retro. El objetivo del proyecto es aprender, experimentar y construir una arquitectura limpia y mantenible mientras se desarrolla un juego completo.

---

## 🎯 Motivación

Este proyecto nació como un desafío personal para mejorar mis habilidades en:

- Desarrollo con **Unity**
- Programación en **C#**
- Diseño de niveles y mecánicas
- Organización de un proyecto escalable
- Buenas prácticas de arquitectura de videojuegos

Desierto Retro Buscador es un laboratorio de aprendizaje convertido en un juego.

---

## 🛠️ ¿Por qué Unity?

Elegí usar Unity porque ofrece:

- 🔹 Soporte sólido para proyectos 2D  
- 🔹 Un lenguaje cómodo y flexible (C#)  
- 🔹 Herramientas claras para animación, físicas y depuración  
- 🔹 Facilidad para estructurar pruebas y componentes reutilizables  
- 🔹 Flujo de trabajo ágil para proyectos individuales  

Unity permitió centrarme en el diseño y en la lógica del juego sin complicaciones innecesarias.

---

## 🎮 ¿Qué incluye el juego?

Actualmente el proyecto contiene:

- Movimiento y mecánicas esenciales de exploración  
- Interacción con objetos del entorno  
- Enemigos con comportamiento básico  
- Primeros niveles jugables  
- Sistema de transición entre escenas  
- Base para extender el proyecto con nuevas funciones  

El juego está en desarrollo activo y seguirá expandiéndose.

---

## 📦 Instalación

1. Clona o descarga este repositorio.  
2. Abre la carpeta del proyecto en **Unity**.  
3. Ejecuta el juego desde la **escena inicial** indicada en la carpeta principal.

---

## ⌨️ Controles

El juego soporta:

- **Teclado**
- **Gamepad**

Los controles pueden actualizarse en versiones futuras.

---

## 👨‍💻 Para desarrolladores

Si deseas revisar o modificar el proyecto:

- Ejecuta el juego desde la escena inicial definida para evitar duplicación de gestores globales.
- El proyecto utiliza un **Game Manager persistente** para manejar datos entre escenas.
- Los componentes están organizados para facilitar su reutilización.
- Nuevas funcionalidades deben mantener bajo acoplamiento y alta cohesión.
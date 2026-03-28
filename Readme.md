# Zombpocalypsis Terminal - Java Edition

Interfaz de terminal para la gestión de suministros en un juego post-apocalíptico, creada originalmente para funcionar con un **Back End** de **NodeJS** y una **Database no relacional**, acá es refactorizada para integrar un backend en **Java 17** con **Spring Boot**.

**[>>> Probá la terminal acá <<<](https://elmoteroloco.github.io/zombpocalypsis-terminal)**

---

## Sobre el Proyecto

Esta versión de la terminal evoluciona desde una arquitectura NodeJS hacia un ecosistema **Java Backend**. Se busca migrar la lógica de negocio y persistencia a una base de datos SQL, manteniendo la compatibilidad con el cliente frontend estático.

El objetivo es proporcionar una interfaz inmersiva donde el jugador, a través de comandos, interactúa con el mundo del juego para:

*   Comerciar con otros supervivientes (comprar/vender).
*   Gestionar su inventario personal (la "mochila").
*   Saquear recursos de diferentes locaciones.

La elección de tecnologías livianas (HTML, CSS y JavaScript puro) es deliberada, buscando una performance óptima y reforzando una estética retro y post-apocalíptica, donde los recursos computacionales serían limitados.

---

### Tecnologías Utilizadas

*   HTML5
*   CSS3
*   JavaScript

---

## Features Actuales

*   **Autenticación Segura:** Comando `login` para obtener un token JWT y acceder a operaciones protegidas.
*   **Gestión de Inventario Global (CRUD):**
    *   `inventario`: Lista todos los suministros disponibles en el mundo.
    *   `inspeccionar <id>`: Muestra los detalles de un suministro específico.
    *   `crear`, `actualizar`, `eliminar`: Comandos de administración para gestionar el catálogo global de ítems.
*   **Interfaz Inmersiva:** Diseño y efectos que emulan una terminal CRT clásica.
*   **Sistema de Ayuda:** Comando `ayuda` para guiar al usuario sobre los comandos disponibles.

---

## Roadmap de Evolución

1.  **Fase 1 (Actual):** Frontend estático con estética Ámbar.
2.  **Fase 2:** Conexión con API REST desarrollada en Java 17 / Spring Boot.
3.  **Fase 3:** Migración de persistencia de Firestore a SQL (PostgreSQL/MySQL) mediante Hibernate/JPA.

---

## Licencia

Este proyecto está bajo la Licencia MIT. Podés ver el archivo LICENSE para más detalles.

---

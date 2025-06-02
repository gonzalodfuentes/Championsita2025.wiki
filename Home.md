
# 🏆 Championsita 2025

Bienvenido a la wiki oficial de **Championsita 2025**, un proyecto de videojuego multijugador de fútbol 2D desarrollado en Java utilizando **LibGDX**, como trabajo final para la materia **Programación sobre Redes**.

---

## 📌 Índice

- [1. Propuesta del Proyecto](#1-propuesta-del-proyecto)
- [2. Diseño del Juego](#2-diseño-del-juego)
- [3. Modalidades del Juego](#3-modalidades-del-juego)
- [4. Controles](#4-controles)
- [5. Reglas del Partido](#5-reglas-del-partido)
- [6. Comparativa con otros juegos](#6-comparativa-con-otros-juegos)
- [7. Implementación Técnica](#7-implementación-técnica)
- [8. Cronograma de trabajo](#8-cronograma-de-trabajo)
- [9. Documentación adicional](#9-documentación-adicional)

---

## 1. Propuesta del Proyecto

### 🎯 Objetivo

Desarrollar un videojuego en red de fútbol 2D para PC, utilizando **Java + LibGDX**, con modalidades multijugador locales y online.

### 📦 Alcance

#### Alcance general

- Modo Práctica
- Modo Local (2 jugadores en la misma PC)
- Modo Online (2 jugadores en red)
- Modalidades especiales y físicas del juego
- Lobby previo, marcador, tiempos y eventos de juego

#### Alcance mínimo

- Implementar los 5 modos de juego (Fútbol, Futsal, Real Fútbol, Real Futsal y Especial)
- Implementar todos los avatares posibles
- Establecer el sistema de lobby, goles, tiempos y menú funcional

### 🧠 Inspiración

Juego basado en el estilo de **HaxBall** con varias mecánicas agregadas y mayor profundidad de modos.

📺 Video de referencia:

- [Video de juego con vista superior](https://www.youtube.com/watch?v=8DrTZ92M1sg)
- [Video de HaxBall](https://www.youtube.com/watch?v=Be6rb7WxCs8)

---

## 2. Diseño del Juego

### 🎨 Vista general

- Estilo 2D top-down
- Canchas inspiradas en el fútbol argentino

### 🧭 Menú principal

- Modo Práctica
- Modo Online
- Modo Local
- Opciones
- Inventario

![image](https://github.com/user-attachments/assets/7d0e6930-e66a-4dc3-bb58-8a806a9ff7f3)

### 🕹️ Jugabilidad

- Estilo similar a HaxBall pero con:
  - Estamina
  - Avatares
  - Modalidades con reglas reales
  - Modo Especial con personajes únicos
  - Diferente estética, sonidos, música y animaciones

![image](https://github.com/user-attachments/assets/85e22665-4bfe-4207-85c7-326e1bca4eed)

---

## 3. Modalidades del Juego

Cada modalidad tiene su propia cancha, física y reglas:

### ⚽ Fútbol

- Pelota grande
- Arcos grandes
- Reglas: laterales, córners, saque de arco, *powershot* tras 5s de posesión

### 🏟️ Futsal

- Pelota pequeña y rápida
- Arcos chicos
- Rebotan en las paredes

### 🧾 Real Futsal

- Igual a Futsal, pero con:
  - Tiros libres
  - Penales por contacto prolongado
  - Reglas más estrictas (sin tarjetas)

### 🏆 Real Fútbol

- Igual a Fútbol, pero con:
  - Tiros libres
  - Penales

### 🧬 Modo Especial

- Habilidades únicas para cada jugador
- Se votan y asignan antes del partido
- Pelota rebota en las paredes

#### 🧙‍♂️ Personajes Especiales

| Habilidad   | Tamaño   | Velocidad | Fuerza | Estamina | Extra                                                                 |
|-------------|----------|-----------|--------|----------|-----------------------------------------------------------------------|
| Neutro      | Normal   | Normal    | Normal | Normal   | Sin ventajas ni desventajas                                          |
| Grandote    | Grande   | Baja      | Alta   | Normal   | Fuerza alta con estamina completa                                    |
| Pequeñín    | Pequeño  | Alta      | Baja   | Normal   | Se congela 1s al agotar estamina                                     |
| Empujón     | Normal   | Normal    | Normal | -25%     | Empuja jugadores con estamina llena                                  |
| Zurdo       | Normal   | Normal    | Baja   | +25%     | Dispara con comba arriba/izquierda                                   |
| Diestro     | Normal   | Normal    | Baja   | +25%     | Dispara con comba abajo/derecha                                      |
| Atleta      | Grande   | Normal    | Normal | -50%     | Más rápido, se vuelve lento sin estamina                             |
| Extremista  | Normal   | Variable  | Normal | Normal   | +25% velocidad tras meter gol / -25% tras recibir                    |

#### ⚡ Estamina

- Sprint consume 1% cada 0.2s
- Se recarga después de 5s sin usarla
- Colores:
  - 🔵 Celeste: completa
  - 🟡 Amarilla: en uso
  - 🟠 Naranja: recargando (interrumpible)
  - 🔴 Roja: recargando (no usable)

![image](https://github.com/user-attachments/assets/3b35437b-cf4c-4217-b4fc-6a7ac5095cd4)

---

## 4. Controles

| Acción   | Tecla                        |
|----------|-----------------------------|
| Moverse  | `W`, `A`, `S`, `D`           |
| Disparo  | `Ctrl derecho` o `Espacio`   |
| Sprint   | `Shift izquierdo`            |

---

## 5. Reglas del Partido

### ⚽ Goles

- Se suman al cruzar la línea del arco
- Goles en contra son válidos
- Registro del autor de cada gol

### ⏱️ Tiempo y goles

- Tiempo elegible: 1 a 4 minutos
- Goles máximos: 0 a 5

### 👤 Jugadores

- Selección de avatar previa
- Nombres visibles
- Desconexión: el jugador se pierde (o termina la partida si es el host)

### 🎮 Host

- Elige mapa, tiempo y modo
- Inicia y finaliza el partido

![image](https://github.com/user-attachments/assets/ede29c82-af2b-4dbf-a8da-41eeb2269a06)

---

## 6. Comparativa con otros juegos

### Basado en:

- [HaxBall](https://www.youtube.com/watch?v=Be6rb7WxCs8)

### Diferencias destacadas:

- Votación de modos
- Modalidades realistas
- Avatares con atributos
- Sistema de estamina
- Animaciones personalizadas
- Estética propia y música

---

## 7. Implementación Técnica

- Lenguaje: **Java**
- Framework: **LibGDX**
- Arquitectura: cliente-servidor
- Sincronización en red con lógica de "host" y "clientes"
- Sistemas de:
  - Física de pelota/jugadores
  - Menú e interfaz
  - Lobby de conexión
  - Control de eventos de partido

---

## 8. Cronograma de trabajo

| Fase                   | Estado           |
|------------------------|------------------|
| Diseño y propuesta     | 🟡 En progreso  |
| Implementación básica  | 🔲 Pendiente    |
| Lógica de red          | 🔲 Pendiente    |
| Pulido y testeo        | 🔲 Pendiente    |

---

## 9. Documentación adicional

- 📄 Propuesta completa (Word)
- 📺 Videos de referencia:
  - [Juego vista superior](https://www.youtube.com/watch?v=8DrTZ92M1sg)
  - [HaxBall](https://www.youtube.com/watch?v=Be6rb7WxCs8)

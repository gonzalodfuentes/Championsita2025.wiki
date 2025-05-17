## Contenidos 

- [Controles del Juego](#controles-del-juego)
- [Mecánicas del Juego](#mecánicas-del-juego)
  - [Modalidad Futsal](#modalidad-futsal)
  - [Modalidad Futbol](#modalidad-futbol)
  - [Modalidad Real Futsal](#modalidad-real-futsal)
  - [Modalidad Real Futbol](#modalidad-real-futbol)
  - [Modalidad Especial](#modalidad-especial)
- [Personajes Especiales](#personajes-especiales)
- [Funcionalidad de la Estamina](#funcionalidad-de-la-estamina)
- [Partidos](#partidos)


# Controles del Juego

- **Moverse**:  
  `W` (adelante), `A` (izquierda), `S` (atrás), `D` (derecha)

- **Disparar**:  
  `CTRL Derecho` o `ESPACIO`

- **Esprintar**:  
  `SHIFT Izquierdo`

---

# Mecánicas del Juego

## Elección de Modalidad / Mapa

- Habrá disponibles **5 modalidades**, cada una con su propio mapa.
- Se votarán entre todos los jugadores.
- En caso de empate, se elegirá al azar entre las más votadas.

---

## Modalidad: **Futsal**

- **Pelota**:  
  - Pequeña  
  - Rápida  

- **Arcos**:  
  - Chicos  
  - Gran profundidad  

- **Extras**:  
  - Rebote  

- **Explicación**:  
  La pelota rebota en las paredes.

---

## Modalidad: **Fútbol**

- **Pelota**:  
  - Grande  
  - Normal  

- **Arcos**:  
  - Grandes  
  - Poca profundidad  

- **Extras**:  
  - Laterales  
  - Corners  
  - Saque de arco  
  - Powershot  

- **Explicación**:
  - Si la pelota sale por la banda → lateral para el equipo que no la sacó.  
  - Si sale por el córner:
    - Si la sacó el equipo que ataca → saque de arco.
    - Si la sacó el equipo que defiende → córner.
  - Si un jugador mantiene contacto con la pelota durante 5 segundos ininterrumpidos → disparo más veloz.

---

## Modalidad: **Real Futsal**

- **Pelota**:  
  - Pequeña  
  - Rápida  

- **Arcos**:  
  - Chicos  
  - Gran profundidad  

- **Extras**:  
  - Laterales  
  - Corners  
  - Saque de arco  
  - Tiro libre  
  - Penales  

- **Explicación**:
  - Lateral y córner igual que modalidad fútbol.
  - Si un jugador corre y se mantiene pegado a un rival por 0.5 segundos → falta:
    - Tiro libre desde esa posición.  
    - Si es dentro del área → penal.  
    - No hay tarjetas.

---

## Modalidad: **Real Fútbol**

- **Pelota**:  
  - Grande  
  - Normal  

- **Arcos**:  
  - Grandes  
  - Poca profundidad  

- **Extras**:  
  - Laterales  
  - Corners  
  - Saque de arco  
  - Tiro libre  
  - Penales  

- **Explicación**:  
  Igual que en "Real Futsal".

---

## Modalidad: **Especial**

- **Pelota**:  
  - Grande  
  - Normal  

- **Arcos**:  
  - Grandes  
  - Poca profundidad  

- **Extras**:  
  - Elección de habilidades  
  - Rebote  

- **Explicación**:  
  - Cada jugador debe elegir **una habilidad** de las 7 posibles + la Neutra.
  - La selección es alternada: primero el equipo rojo, luego el azul, etc.
  - Solo puede repetirse la habilidad **Neutra**.
  - La pelota rebota en las paredes.

---

# Personajes Especiales

| Habilidad   | Tamaño   | Velocidad | Fuerza | Estamina | Extras |
|-------------|----------|-----------|--------|----------|--------|
| **Neutro**  | Normal   | Normal    | Normal | Normal   | No hay |
| **Grandote**| Grande   | Baja      | Normal | Normal   | Fuerza alta si tiene estamina completa. |
| **Pequeñín**| Pequeño  | Alta      | Baja   | Normal   | No arrastra la pelota. Al quedarse sin estamina se congela 1 seg. |
| **Empujón** | Normal   | Normal    | Normal | +25% consumo | Empuja sin fuego amigo si estamina completa. Con fuego amigo si no. No afecta pelota. |
| **Zurdo**   | Normal   | Normal    | Normal | +25% en carga | Disparo con comba arriba/izquierda si estamina llena. Fuerza baja. |
| **Diestro** | Normal   | Normal    | Normal | +25% en carga | Disparo con comba abajo/derecha si estamina llena. Fuerza baja. |
| **Atleta**  | Grande   | Normal    | Normal | +25% rápida | Al agotarse, 2 segundos de lentitud. Consume +50% más. |
| **Extremista** | Normal | Normal | Normal | Normal | +25% velocidad por 10 seg al meter gol. -25% al recibirlo. |

---

# Funcionalidad de la Estamina

- Cada jugador tiene una **barra de estamina** para correr o esprintar.
- Esta barra **aumenta la velocidad** (según personaje).
- Se consume cada **0.2 seg = 1%**, y se recarga a la misma velocidad.
- **Si llega a 0%**, no se puede usar durante 5 segundos.
- Si no se agota del todo, para que se recargue hay que **no usarla por 5 segundos** (pero sí se puede interrumpir).
  
## Colores de la barra:
- **Celeste**: llena al 100%.  
- **Amarillo**: mientras se vacía.  
- **Naranja**: recargando parcialmente (se puede usar).  
- **Rojo**: recargando tras vaciarla por completo (no se puede usar).

---

# Partidos

## Goles

- Al cruzar la línea de gol, se suma un punto al equipo.
- Se puede hacer **gol en contra**.
- Al finalizar, se muestra el **marcador con minuto y autor** de cada gol (si es en contra, indica "jugador AG").
- El equipo que recibe gol tiene **5 segundos para sacar**:
  - Durante ese tiempo, el otro equipo **no puede cruzar la mitad de la cancha ni entrar en el círculo central**.
  - Si no sacan, el bloqueo desaparece.

## Tiempo

- Se elige **antes de comenzar** el partido:
  - **Duración**: 1, 2, 3 o 4 minutos.
  - **Máximo de goles por equipo**: 0 a 5.

## Jugadores

- Los jugadores eligen **avatar** antes del partido.
  - No puede haber dos iguales en el mismo equipo.
  - Selección por turnos.
- Los nombres serán visibles durante el partido.
- Si un jugador se desconecta, su equipo queda en desventaja.
  - Si se desconectan todos, termina el partido.
- El partido **no inicia hasta que todos tengan avatar**.

## Host

- El creador del servidor es el **Host**:
  - Define el tiempo, los goles y arranca la partida.
  - Elige cuándo empieza una vez estén todos listos.
  - Es el único que puede **pausar o terminar el partido antes de tiempo**.

---

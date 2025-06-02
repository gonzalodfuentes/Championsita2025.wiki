<html>
<body>
<!--StartFragment--><h1 data-start="307" data-end="329">🏆 Championsita 2025</h1>
<p data-start="331" data-end="546">Bienvenido a la wiki oficial de <strong data-start="363" data-end="384">Championsita 2025</strong>, un proyecto de videojuego multijugador de fútbol 2D desarrollado en Java utilizando <strong data-start="470" data-end="480">LibGDX</strong>, como trabajo final para la materia <strong data-start="517" data-end="545">Programación sobre Redes</strong>.</p>
<hr data-start="548" data-end="551">
<h2 data-start="553" data-end="565">📌 Índice</h2>
<ul data-start="567" data-end="1043">
<li data-start="567" data-end="623">
<p data-start="569" data-end="623"><a data-start="569" data-end="623" class="" rel="noopener" href="#1-propuesta-del-proyecto">1. Propuesta del Proyecto</a></p>
</li>
<li data-start="624" data-end="668">
<p data-start="626" data-end="668"><a data-start="626" data-end="668" class="" rel="noopener" href="#2-dise%C3%B1o-del-juego">2. Diseño del Juego</a></p>
</li>
<li data-start="669" data-end="723">
<p data-start="671" data-end="723"><a data-start="671" data-end="723" class="" rel="noopener" href="#3-modalidades-del-juego">3. Modalidades del Juego</a></p>
</li>
<li data-start="724" data-end="754">
<p data-start="726" data-end="754"><a data-start="726" data-end="754" class="" rel="noopener" href="#4-controles">4. Controles</a></p>
</li>
<li data-start="755" data-end="803">
<p data-start="757" data-end="803"><a data-start="757" data-end="803" class="" rel="noopener" href="#5-reglas-del-partido">5. Reglas del Partido</a></p>
</li>
<li data-start="804" data-end="872">
<p data-start="806" data-end="872"><a data-start="806" data-end="872" class="" rel="noopener" href="#6-comparativa-con-otros-juegos">6. Comparativa con otros juegos</a></p>
</li>
<li data-start="873" data-end="929">
<p data-start="875" data-end="929"><a data-start="875" data-end="929" class="" rel="noopener" href="#7-implementaci%C3%B3n-t%C3%A9cnica">7. Implementación Técnica</a></p>
</li>
<li data-start="930" data-end="984">
<p data-start="932" data-end="984"><a data-start="932" data-end="984" class="" rel="noopener" href="#8-cronograma-de-trabajo">8. Cronograma de trabajo</a></p>
</li>
<li data-start="985" data-end="1043">
<p data-start="987" data-end="1043"><a data-start="987" data-end="1043" class="" rel="noopener" href="#9-documentaci%C3%B3n-adicional">9. Documentación adicional</a></p>
</li>
</ul>
<hr data-start="1045" data-end="1048">
<h2 data-start="1050" data-end="1078">1. Propuesta del Proyecto</h2>
<h3 data-start="1080" data-end="1095">🎯 Objetivo</h3>
<p data-start="1096" data-end="1227">Desarrollar un videojuego en red de fútbol 2D para PC, utilizando <strong data-start="1162" data-end="1179">Java + LibGDX</strong>, con modalidades multijugador locales y online.</p>
<h3 data-start="1229" data-end="1243">📦 Alcance</h3>
<h4 data-start="1245" data-end="1265">Alcance general</h4>
<ul data-start="1266" data-end="1456">
<li data-start="1266" data-end="1281">
<p data-start="1268" data-end="1281">Modo Práctica</p>
</li>
<li data-start="1282" data-end="1323">
<p data-start="1284" data-end="1323">Modo Local (2 jugadores en la misma PC)</p>
</li>
<li data-start="1324" data-end="1358">
<p data-start="1326" data-end="1358">Modo Online (2 jugadores en red)</p>
</li>
<li data-start="1359" data-end="1403">
<p data-start="1361" data-end="1403">Modalidades especiales y físicas del juego</p>
</li>
<li data-start="1404" data-end="1456">
<p data-start="1406" data-end="1456">Lobby previo, marcador, tiempos y eventos de juego</p>
</li>
</ul>
<h4 data-start="1458" data-end="1477">Alcance mínimo</h4>
<ul data-start="1478" data-end="1674">
<li data-start="1478" data-end="1566">
<p data-start="1480" data-end="1566">Implementar los 5 modos de juego (Fútbol, Futsal, Real Fútbol, Real Futsal y Especial)</p>
</li>
<li data-start="1567" data-end="1608">
<p data-start="1569" data-end="1608">Implementar todos los avatares posibles</p>
</li>
<li data-start="1609" data-end="1674">
<p data-start="1611" data-end="1674">Establecer el sistema de lobby, goles, tiempos y menú funcional</p>
</li>
</ul>
<h3 data-start="1676" data-end="1694">🧠 Inspiración</h3>
<p data-start="1695" data-end="1796">Juego basado en el estilo de <strong data-start="1724" data-end="1735">HaxBall</strong> con varias mecánicas agregadas y mayor profundidad de modos.</p>
<p data-start="1798" data-end="1821">📺 Video de referencia:</p>
<ul data-start="1823" data-end="1971">
<li data-start="1823" data-end="1905">
<p data-start="1825" data-end="1905"><a data-start="1825" data-end="1905" class="" rel="noopener" target="_new" href="https://www.youtube.com/watch?v=8DrTZ92M1sg">Video de juego con vista superior</a></p>
</li>
<li data-start="1906" data-end="1971">
<p data-start="1908" data-end="1971"><a data-start="1908" data-end="1971" class="" rel="noopener" target="_new" href="https://www.youtube.com/watch?v=Be6rb7WxCs8">Video de HaxBall</a></p>
</li>
</ul>
<hr data-start="1973" data-end="1976">
<h2 data-start="1978" data-end="2000">2. Diseño del Juego</h2>
<h3 data-start="2002" data-end="2022">🎨 Vista general</h3>
<ul data-start="2023" data-end="2087">
<li data-start="2023" data-end="2043">
<p data-start="2025" data-end="2043">Estilo 2D top-down</p>
</li>
<li data-start="2044" data-end="2087">
<p data-start="2046" data-end="2087">Canchas inspiradas en el fútbol argentino</p>
</li>
</ul>
<h3 data-start="2089" data-end="2110">🧭 Menú principal</h3>
<ul data-start="2111" data-end="2177">
<li data-start="2111" data-end="2126">
<p data-start="2113" data-end="2126">Modo Práctica</p>
</li>
<li data-start="2127" data-end="2140">
<p data-start="2129" data-end="2140">Modo Online</p>
</li>
<li data-start="2141" data-end="2153">
<p data-start="2143" data-end="2153">Modo Local</p>
</li>
<li data-start="2154" data-end="2164">
<p data-start="2156" data-end="2164">Opciones</p>
</li>
<li data-start="2165" data-end="2177">
<p data-start="2167" data-end="2177">Inventario</p>
</li>
</ul>
<p data-start="2179" data-end="2241">📸 <strong data-start="2182" data-end="2241">[Agregar aquí una captura del menú principal del juego]</strong></p>
<h3 data-start="2243" data-end="2262">🕹️ Jugabilidad</h3>
<ul data-start="2263" data-end="2453">
<li data-start="2263" data-end="2453">
<p data-start="2265" data-end="2299">Estilo similar a HaxBall pero con:</p>
<ul data-start="2302" data-end="2453">
<li data-start="2302" data-end="2312">
<p data-start="2304" data-end="2312">Estamina</p>
</li>
<li data-start="2315" data-end="2325">
<p data-start="2317" data-end="2325">Avatares</p>
</li>
<li data-start="2328" data-end="2359">
<p data-start="2330" data-end="2359">Modalidades con reglas reales</p>
</li>
<li data-start="2362" data-end="2399">
<p data-start="2364" data-end="2399">Modo Especial con personajes únicos</p>
</li>
<li data-start="2402" data-end="2453">
<p data-start="2404" data-end="2453">Diferente estética, sonidos, música y animaciones</p>
</li>
</ul>
</li>
</ul>
<p data-start="2455" data-end="2506">📸 <strong data-start="2458" data-end="2506">[Agregar imagen alusiva al gameplay general]</strong></p>
<hr data-start="2508" data-end="2511">
<h2 data-start="2513" data-end="2540">3. Modalidades del Juego</h2>
<p data-start="2542" data-end="2597">Cada modalidad tiene su propia cancha, física y reglas:</p>
<h3 data-start="2599" data-end="2611">⚽ Fútbol</h3>
<ul data-start="2612" data-end="2720">
<li data-start="2612" data-end="2627">
<p data-start="2614" data-end="2627">Pelota grande</p>
</li>
<li data-start="2628" data-end="2643">
<p data-start="2630" data-end="2643">Arcos grandes</p>
</li>
<li data-start="2644" data-end="2720">
<p data-start="2646" data-end="2720">Reglas: laterales, córners, saque de arco, <em data-start="2689" data-end="2700">powershot</em> tras 5s de posesión</p>
</li>
</ul>
<h3 data-start="2722" data-end="2736">🏟️ Futsal</h3>
<ul data-start="2737" data-end="2802">
<li data-start="2737" data-end="2762">
<p data-start="2739" data-end="2762">Pelota pequeña y rápida</p>
</li>
<li data-start="2763" data-end="2777">
<p data-start="2765" data-end="2777">Arcos chicos</p>
</li>
<li data-start="2778" data-end="2802">
<p data-start="2780" data-end="2802">Rebotan en las paredes</p>
</li>
</ul>
<h3 data-start="2804" data-end="2822">🧾 Real Futsal</h3>
<ul data-start="2823" data-end="2943">
<li data-start="2823" data-end="2943">
<p data-start="2825" data-end="2850">Igual a Futsal, pero con:</p>
<ul data-start="2853" data-end="2943">
<li data-start="2853" data-end="2867">
<p data-start="2855" data-end="2867">Tiros libres</p>
</li>
<li data-start="2870" data-end="2903">
<p data-start="2872" data-end="2903">Penales por contacto prolongado</p>
</li>
<li data-start="2906" data-end="2943">
<p data-start="2908" data-end="2943">Reglas más estrictas (sin tarjetas)</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="2945" data-end="2963">🏆 Real Fútbol</h3>
<ul data-start="2964" data-end="3020">
<li data-start="2964" data-end="3020">
<p data-start="2966" data-end="2991">Igual a Fútbol, pero con:</p>
<ul data-start="2994" data-end="3020">
<li data-start="2994" data-end="3008">
<p data-start="2996" data-end="3008">Tiros libres</p>
</li>
<li data-start="3011" data-end="3020">
<p data-start="3013" data-end="3020">Penales</p>
</li>
</ul>
</li>
</ul>
<h3 data-start="3022" data-end="3042">🧬 Modo Especial</h3>
<ul data-start="3043" data-end="3151">
<li data-start="3043" data-end="3081">
<p data-start="3045" data-end="3081">Habilidades únicas para cada jugador</p>
</li>
<li data-start="3082" data-end="3120">
<p data-start="3084" data-end="3120">Se votan y asignan antes del partido</p>
</li>
<li data-start="3121" data-end="3151">
<p data-start="3123" data-end="3151">Pelota rebota en las paredes</p>
</li>
</ul>
<h4 data-start="3153" data-end="3185">🧙‍♂️ Personajes Especiales</h4>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Habilidad | Tamaño | Velocidad | Fuerza | Estamina | Extra
-- | -- | -- | -- | -- | --
Neutro | Normal | Normal | Normal | Normal | Sin ventajas ni desventajas
Grandote | Grande | Baja | Alta | Normal | Fuerza alta con estamina completa
Pequeñín | Pequeño | Alta | Baja | Normal | Se congela 1s al agotar estamina
Empujón | Normal | Normal | Normal | -25% | Empuja jugadores con estamina llena
Zurdo | Normal | Normal | Baja | +25% | Dispara con comba arriba/izquierda
Diestro | Normal | Normal | Baja | +25% | Dispara con comba abajo/derecha
Atleta | Grande | Normal | Normal | -50% | Más rápido, se vuelve lento sin estamina
Extremista | Normal | Variable | Normal | Normal | +25% velocidad tras meter gol / -25% tras recibir

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="6475" data-end="6478">
<h2 data-start="6480" data-end="6509">9. Documentación adicional</h2>
<ul data-start="6511" data-end="6741">
<li data-start="6511" data-end="6583">
<p data-start="6513" data-end="6583">📄 <a data-start="6516" data-end="6583" class="cursor-pointer" rel="noopener">Propuesta completa (Word)</a></p>
</li>
<li data-start="6584" data-end="6741">
<p data-start="6586" data-end="6610">📺 Videos de referencia:</p>
<ul data-start="6613" data-end="6741">
<li data-start="6613" data-end="6682">
<p data-start="6615" data-end="6682"><a data-start="6615" data-end="6682" class="" rel="noopener" target="_new" href="https://www.youtube.com/watch?v=8DrTZ92M1sg">Juego vista superior</a></p>
</li>
<li data-start="6685" data-end="6741">
<p data-start="6687" data-end="6741"><a data-start="6687" data-end="6741" class="" rel="noopener" target="_new" href="https://www.youtube.com/watch?v=Be6rb7WxCs8">HaxBall</a></p>
</li>
</ul>
</li>
</ul>
<!--EndFragment-->
</body>
</html>


 🏆 Championsita 2025
Bienvenido a la wiki oficial de Championsita 2025, un proyecto de videojuego multijugador de fútbol 2D desarrollado en Java utilizando LibGDX, como trabajo final para la materia Programación sobre Redes.

📌 Índice
[1. Propuesta del Proyecto](https://github.com/gonzalodfuentes/Championsita2025/wiki/Home/_edit#1-propuesta-del-proyecto)

[2. Diseño del Juego](https://github.com/gonzalodfuentes/Championsita2025/wiki/Home/_edit#2-dise%C3%B1o-del-juego)

[3. Modalidades del Juego](https://github.com/gonzalodfuentes/Championsita2025/wiki/Home/_edit#3-modalidades-del-juego)

[4. Controles](https://github.com/gonzalodfuentes/Championsita2025/wiki/Home/_edit#4-controles)

[5. Reglas del Partido](https://github.com/gonzalodfuentes/Championsita2025/wiki/Home/_edit#5-reglas-del-partido)

[6. Comparativa con otros juegos](https://github.com/gonzalodfuentes/Championsita2025/wiki/Home/_edit#6-comparativa-con-otros-juegos)

[7. Implementación Técnica](https://github.com/gonzalodfuentes/Championsita2025/wiki/Home/_edit#7-implementaci%C3%B3n-t%C3%A9cnica)

[8. Cronograma de trabajo](https://github.com/gonzalodfuentes/Championsita2025/wiki/Home/_edit#8-cronograma-de-trabajo)

[9. Documentación adicional](https://github.com/gonzalodfuentes/Championsita2025/wiki/Home/_edit#9-documentaci%C3%B3n-adicional)

1. Propuesta del Proyecto
🎯 Objetivo
Desarrollar un videojuego en red de fútbol 2D para PC, utilizando Java + LibGDX, con modalidades multijugador locales y online.

📦 Alcance
Alcance general
Modo Práctica

Modo Local (2 jugadores en la misma PC)

Modo Online (2 jugadores en red)

Modalidades especiales y físicas del juego

Lobby previo, marcador, tiempos y eventos de juego

Alcance mínimo
Implementar los 5 modos de juego (Fútbol, Futsal, Real Fútbol, Real Futsal y Especial)

Implementar todos los avatares posibles

Establecer el sistema de lobby, goles, tiempos y menú funcional

🧠 Inspiración
Juego basado en el estilo de HaxBall con varias mecánicas agregadas y mayor profundidad de modos.

📺 Video de referencia:

[Video de juego con vista superior](https://www.youtube.com/watch?v=8DrTZ92M1sg)

[Video de HaxBall](https://www.youtube.com/watch?v=Be6rb7WxCs8)

2. Diseño del Juego
🎨 Vista general
Estilo 2D top-down

Canchas inspiradas en el fútbol argentino

🧭 Menú principal
Modo Práctica

Modo Online

Modo Local

Opciones

Inventario

📸 [Agregar aquí una captura del menú principal del juego]

🕹️ Jugabilidad
Estilo similar a HaxBall pero con:

Estamina

Avatares

Modalidades con reglas reales

Modo Especial con personajes únicos

Diferente estética, sonidos, música y animaciones

📸 [Agregar imagen alusiva al gameplay general]

3. Modalidades del Juego
Cada modalidad tiene su propia cancha, física y reglas:

⚽ Fútbol
Pelota grande

Arcos grandes

Reglas: laterales, córners, saque de arco, powershot tras 5s de posesión

🏟️ Futsal
Pelota pequeña y rápida

Arcos chicos

Rebotan en las paredes

🧾 Real Futsal
Igual a Futsal, pero con:

Tiros libres

Penales por contacto prolongado

Reglas más estrictas (sin tarjetas)

🏆 Real Fútbol
Igual a Fútbol, pero con:

Tiros libres

Penales

🧬 Modo Especial
Habilidades únicas para cada jugador

Se votan y asignan antes del partido

Pelota rebota en las paredes

🧙‍♂️ Personajes Especiales
Habilidad	Tamaño	Velocidad	Fuerza	Estamina	Extra
Neutro	Normal	Normal	Normal	Normal	Sin ventajas ni desventajas
Grandote	Grande	Baja	Alta	Normal	Fuerza alta con estamina completa
Pequeñín	Pequeño	Alta	Baja	Normal	Se congela 1s al agotar estamina
Empujón	Normal	Normal	Normal	-25%	Empuja jugadores con estamina llena
Zurdo	Normal	Normal	Baja	+25%	Dispara con comba arriba/izquierda
Diestro	Normal	Normal	Baja	+25%	Dispara con comba abajo/derecha
Atleta	Grande	Normal	Normal	-50%	Más rápido, se vuelve lento sin estamina
Extremista	Normal	Variable	Normal	Normal	+25% velocidad tras meter gol / -25% tras recibir

⚡ Estamina
Sprint consume 1% cada 0.2s

Se recarga después de 5s sin usarla

Colores:

🔵 Celeste: completa

🟡 Amarilla: en uso

🟠 Naranja: recargando (interrumpible)

🔴 Roja: recargando (no usable)

📸 [Agregar imagen del selector de personaje o habilidades]

4. Controles
Acción	Tecla
Moverse	W, A, S, D
Disparo	Ctrl derecho o Espacio
Sprint	Shift izquierdo

5. Reglas del Partido
⚽ Goles
Se suman al cruzar la línea del arco

Goles en contra son válidos

Registro del autor de cada gol

⏱️ Tiempo y goles
Tiempo elegible: 1 a 4 minutos

Goles máximos: 0 a 5

👤 Jugadores
Selección de avatar previa

Nombres visibles

Desconexión: el jugador se pierde (o termina la partida si es el host)

🎮 Host
Elige mapa, tiempo y modo

Inicia y finaliza el partido

📸 [Agregar imagen del lobby o selección de avatares]

6. Comparativa con otros juegos
Basado en:
[HaxBall](https://www.youtube.com/watch?v=Be6rb7WxCs8)

Diferencias destacadas:
Votación de modos

Modalidades realistas

Avatares con atributos

Sistema de estamina

Animaciones personalizadas

Estética propia y música

7. Implementación Técnica
Lenguaje: Java

Framework: LibGDX

Arquitectura: cliente-servidor

Sincronización en red con lógica de "host" y "clientes"

Sistemas de:

Física de pelota/jugadores

Menú e interfaz

Lobby de conexión

Control de eventos de partido

📸 [Agregar diagrama de arquitectura si se desea]

8. Cronograma de trabajo
Fase	Estado
Diseño y propuesta	✅ Listo
Implementación básica	🟡 En progreso
Lógica de red	⏳ Próximamente
Pulido y testeo	🔲 Pendiente

9. Documentación adicional
📄 Propuesta completa (Word)

📺 Videos de referencia:

[Juego vista superior](https://www.youtube.com/watch?v=8DrTZ92M1sg)

[HaxBall](https://www.youtube.com/watch?v=Be6rb7WxCs8)
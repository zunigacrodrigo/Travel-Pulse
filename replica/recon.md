# Recon map: Roameo: AI Trip Planner (iOS)

Scope: el bucle de grupo (importar inspiración → deslizar atracciones → coincidencias → itinerario optimizado por ruta → enlaces de reserva).
Para: **Travel Pulse** (producto propio). No se publica ningún clon: se estudia el patrón funcional y se construye desde cero, con identidad propia.
Fecha: 2026-12-08
Método: skill `replica-recon` (clean-room: funcionalidad y patrones de uso, nunca código, diseño, textos ni contenido de terceros).

## Sources

| # | fuente | URL | estado |
| --- | --- | --- | --- |
| 1 | Ficha de App Store (texto, ficha técnica, valoraciones) | https://apps.apple.com/us/app/roameo-ai-trip-planner/id6748898199 | **leída** |
| 2 | Entrevista en PhocusWire | https://www.phocuswire.com/interviews/startups/startup-stage-roameo-targets-group-travel-planning-swipe-match-interface | encontrada, **no leída** |
| 3 | Capturas de pantalla de la app | — | **pendientes**: las aporta el usuario desde su propio iPhone |
| 4 | Términos de uso | la ficha enlaza el EULA estándar de Apple | las «condiciones propias del 28-ene-2026» que citó ChatGPT **no se pudieron confirmar** |

Hechos de la ficha (públicos): proveedor Silvertree Ventures Limited; gratis; iOS 17+; categoría Viajes; valoración 4,5 con 27 valoraciones. La página **no trae texto de reseñas**, solo el recuento.
Aviso de nombre: existe otra ficha «Roameo: Plan & Organize Trips» con otra empresa; no es la misma app.

## Core loop

Un grupo desliza atracciones al estilo Tinder, la app halla lo que coincide y arma un itinerario de varios días optimizado por ruta.

## Screens (INFERIDAS de la ficha; confianza baja hasta tener capturas)

| ID | pantalla | cómo se llega | propósito | componentes clave | estados vistos |
| --- | --- | --- | --- | --- | --- |
| S01 | Importar inspiración | inicio de un viaje | traer ideas desde Instagram, TikTok, Xiaohongshu | campo de enlace, lista de lugares detectados | sin ver |
| S02 | Crear viaje e invitar | tras S01 | definir destino/fechas e invitar amigos | formulario, enlace de invitación | sin ver |
| S03 | Swipe de atracciones | viaje creado | votar sí/no cada atracción | tarjeta con foto, botones, contador | sin ver |
| S04 | Ranking del grupo | tras votar | ver las atracciones más votadas por todos | lista ordenada, votos por persona | sin ver |
| S05 | Itinerario multi-día | desde S04 | plan optimizado por ruta | línea de tiempo, mapa | sin ver |
| S06 | Reservas | desde S05 | enlaces a Klook, Trip.com, Agoda; «lo más barato» | lista de ofertas con enlace | sin ver |

## Flows

```
F01 El grupo decide qué hacer
    S02 -> S03 (cada miembro) -> S04 -> S05
    clics en el camino feliz: sin medir
    borde: un miembro no vota, empates, nadie coincide, miembro tardío
F02 Importar inspiración social
    S01 -> S02
    borde: enlace privado o inválido (riesgo legal: ver «Qué no se clona»)
F03 Reservar
    S05 -> S06
```

## Components
Tarjeta deslizable (foto, nombre, acciones sí/no), lista ordenada por votos, línea de tiempo de itinerario, enlace de invitación, tarjeta de oferta de reserva. Variantes y estados: **sin ver** (requiere capturas).

## Data model (inferido, confianza baja)

```
User(id, nombre)  Trip(id, destino, fechas, miembros)  Member(user, trip)
Attraction(id, nombre, foto, ubicación, fuente)
Vote(member, attraction, valor)            # el swipe
Consensus(trip, attraction, puntaje)       # coincidencias del grupo
Itinerary(trip, día) -> Item(attraction, hora, traslado)
BookingLink(attraction, proveedor, url, precio?)
evidencia: texto de la ficha; confianza: baja (sin capturas ni cuenta propia)
```

## Qué no se clona (skip)
- **El catálogo de atracciones** y su contenido: es suyo. El nuestro sale de OpenStreetMap, Wikipedia/Commons, Wikidata y Wikivoyage.
- **Importar desde Instagram/TikTok/Xiaohongshu:** depende de acceso que sus términos suelen prohibir; fuera de alcance.
- **Alianzas de reserva (Klook, Trip.com, Agoda):** son acuerdos comerciales suyos.
- **Su red de usuarios y su marca.**

## Size (para la versión de Travel Pulse)
Swipe individual con fotos reales: **S**. Votación de grupo por enlace (sin cuentas obligatorias): **M**. Itinerario por ruta: ya existe (motor de Mi día). Importar de redes: **fuera de alcance**. Reservas con comisión: **fuera de alcance por ahora**.

## Lo que Travel Pulse añade y Roameo (según su ficha) no declara
1. **Cada tarjeta dice la verdad de hoy:** si abre, clima y aire, traslado en transporte público, avisos de la calle, aviso de viajeros. Se desliza sobre lugares reales, no sobre fotos.
2. **Consenso de grupo con restricciones reales:** lo que coincide, pero que además cabe en horarios y distancias.
3. **Sensores humanos:** (a) pasivos y abiertos desde el día uno (lecturas de Wikipedia, notas de OpenStreetMap, observaciones ciudadanas); (b) activos con PulseMesh (reportes corroborados); (c) al terminar el día, un toque: «¿estaba como esperabas?».
4. **Honestidad por dato:** fuente, fecha y confianza; lo desconocido se muestra como desconocido.
5. **Plan B por parada** y replanificación con aprobación y deshacer.
6. **Ánimo del día** y variedad («descubrir lo menos conocido»).

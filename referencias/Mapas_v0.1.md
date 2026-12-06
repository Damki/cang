# CANG — Especificación de mapas y generación de niveles

**Versión:** 0.1 · Propuesta técnica pendiente de aprobación  
**Referencia:** Pang arcade (Mitchell, 1989)  
**Alcance:** campaña, geometría, obstáculos, física, generación reproducible y validación.

## 1. Análisis del referente

Pang organiza 50 pantallas cerradas en 17 localizaciones, normalmente tres fases por lugar (mañana, tarde y noche), salvo la última, con dos. El fondo cambia sin ser necesariamente parte de la geometría física. El jugador se mueve horizontalmente, escala y dispara hacia arriba; no salta libremente. Los globos se dividen en cuatro tamaños sucesivos. Las plataformas fijas, rompibles y ocultas, las escaleras y las superficies resbaladizas modifican las rutas y los rebotes. La dificultad surge de combinar geometría, amenazas y tiempo, no solamente de aumentar velocidad.

La siguiente clasificación es una síntesis de patrones documentados, no una extracción de las coordenadas de las 50 pantallas originales. No se han medido fotogramas ni constantes del arcade.

| Patrón | Función táctica | Adaptación CANG |
|---|---|---|
| Arena abierta | Enseñar rebotes y disparos | Pradera inicial |
| Plataforma suspendida | Interrumpir disparos y rebotes | Repisa de madera |
| Barrera rompible | Liberar amenazas retenidas | Bloques de cristal |
| Compartimentos | Separar trayectorias y crear prioridades | Muros parciales |
| Plataformas escalonadas | Cambiar altura de ataque | Estanterías con escaleras |
| Techo bajo | Reducir tiempo de reacción | Túnel parcial |
| Bloques ocultos | Premiar exploración mediante disparos | Bloque secreto |
| Suelo helado | Aumentar distancia de frenado | Lago congelado |
| Combinación avanzada | Exigir planificación y precisión | Fortaleza final |

## 2. Reglas de diseño

- Pantalla única, cámara fija, sin desplazamiento lateral del escenario.
- Objetivo: eliminar todas las gotas y sus descendientes antes de agotar el tiempo.
- Gatitos con desplazamiento horizontal y escalada; sin salto en modo clásico.
- Gotas con colisión circular independiente de su silueta visual de lágrima.
- Cuatro tamaños: XL, L, M, S. Cada impacto divide en dos gotas del tamaño siguiente; S desaparece.
- Las plataformas deben crear decisiones, no bloquear permanentemente el progreso.
- El fondo es decorativo; únicamente los elementos registrados como colisionadores afectan al juego.
- Mantener rutas y amenazas legibles; no colocar decoración que se confunda con obstáculos.

## 3. Sistema de coordenadas y métricas propuestas

Resolución lógica: 960 × 600 (relación 8:5, inspirada en el arcade). Origen superior izquierdo, X hacia la derecha, Y hacia abajo. Escalado uniforme con bandas si la pantalla no coincide. HUD separado del área jugable.

| Parámetro | Valor inicial |
|---|---:|
| Área jugable | x=0..960, y=48..576 |
| Suelo | y=576 |
| Cuadrícula de edición | 24 px |
| Hitbox gatito | 28 × 40 px |
| Velocidad horizontal | 240 px/s |
| Velocidad escalada | 150 px/s |
| Gravedad | 1000 px/s² |
| Simulación | 60 Hz fijo |
| Grosor plataforma | 24 px |
| Ancho escalera | 24–48 px |
| Pasillo horizontal recomendado | ≥ 72 px |
| Separación vertical transitable | ≥ 64 px |
| Velocidad arpón | 650 px/s |

Valores de partida para prototipado, no mediciones de Pang. Ajustar tras pruebas.

| Gota | Radio px | Velocidad horizontal px/s | Altura de rebote px | Impactos totales por árbol |
|---|---:|---:|---:|---:|
| XL | 48 | 100 | 330 | 15 |
| L | 32 | 125 | 235 | 7 |
| M | 20 | 155 | 135 | 3 |
| S | 10 | 185 | 55 | 1 |

Velocidad vertical de rebote: `-sqrt(2*g*h)`. Aplicar al contacto con superficie superior horizontal. En paredes invertir vx; en techo invertir vy hacia abajo. Usar detección continua o subpasos para evitar atravesar obstáculos. Al dividir, buscar dos posiciones libres cercanas, asignar vx opuestos y un impulso ascendente; si no caben, diferir el nacimiento sin perder descendientes. No permitir que la gota atraviese sólidos.

## 4. Catálogo de obstáculos

| ID | Geometría | Gatito | Gota | Arpón | Parámetros |
|---|---|---|---|---|---|
| SOLID | Rectángulo | Sólido | Rebota | Detiene | x,y,w,h |
| BREAKABLE | Rectángulo | Sólido hasta romperse | Rebota | Daña y termina | hp=1 por defecto |
| HIDDEN | Rectángulo invisible | No bloquea | No bloquea | Activa y termina | rewardId, hp=1 |
| LADDER | Sensor rectangular | Escalable | Ignora | Ignora | top,bottom,platformId |
| ICE | Tramo de superficie | Menor fricción | Rebote normal | Igual a soporte | friction=0.15 |
| DECOR | Sprite | Ignora | Ignora | Ignora | assetId, layer |
| MOVING | Rectángulo móvil | Transporta | Rebota | Detiene | ruta, periodo, fase |
| TIMED | Rectángulo intermitente | Sólido si activo | Rebota si activo | Detiene si activo | onMs,offMs,phaseMs |

SOLID, BREAKABLE, HIDDEN, LADDER e ICE forman el catálogo clásico propuesto. MOVING y TIMED son extensiones opcionales, fuera del MVP. El comportamiento exacto de HIDDEN es una decisión de CANG, no una afirmación sobre todas las versiones originales.

### Escaleras y plataformas

La escalera debe conectar dos superficies transitables. Al pulsar arriba/abajo dentro del sensor, centrar al gatito en X y suspender gravedad. Permitir atravesar únicamente la plataforma asociada por su acceso de escalera; al salir, colocar los pies sobre la superficie. Si una plataforma rompible desaparece, el gatito cae hasta el siguiente soporte. No permitir escaleras que terminen dentro de un sólido sin salida.

### Armas y colisiones

El arpón normal se extiende verticalmente desde el gatito; toda su longitud activa detecta gotas. Termina al alcanzar techo, sólido o bloque rompible. El arpón adhesivo permanece anclado durante un tiempo configurable. El doble arpón permite dos cables activos. El arma rápida no rompe bloques por defecto; ningún mapa debe exigirla para completarse. Priorizar el primer impacto geométrico y resolver empates por ID estable.

## 5. Arquetipos de mapas

Leyenda: `#` fijo, `B` rompible, `H` oculto (solo editor), `|` escalera, `O` gota, `P` aparición, `=` suelo. Diagramas esquemáticos, no coordenadas definitivas.

```text
A — Arena abierta         B — Repisa central
+------------------+      +------------------+
|       O          |      |   O          O   |
|                  |      |      ######      |
|                  |      |                  |
| P                |      | P                |
+==================+      +==================+

C — Liberación            D — Escalada
+------------------+      +------------------+
|       O          |      |         O        |
|    ##BBBB##      |      |       #######    |
|                  |      |       |          |
| P                |      | P     |          |
+==================+      +==================+

E — Compartimentos        F — Alturas múltiples
+------------------+      +------------------+
| O       #    O   |      | O        O       |
|         #        |      |   ####     ###   |
|     BBB          |      |   |   BBB  |     |
| P                |      | P |        |     |
+==================+      +==================+
```

En C debe existir una posición de disparo bajo B. En D y F las escaleras deben ser accesibles desde el suelo. En E el muro no debe separar totalmente el espacio transitable sin una conexión alternativa.

## 6. Progresión de campaña propuesta

Diez mundos originales de cinco fases (50 mapas), sin copiar la distribución exacta de Pang. Cada mundo introduce una idea, la practica y la combina con las anteriores.

| Fases | Mundo | Foco | Presupuesto de impactos inicial |
|---|---|---|---:|
| 1–5 | Jardín de los gatitos | Arena abierta, gotas básicas | 3–15 |
| 6–10 | Barrio de tejados | Repisas fijas | 7–22 |
| 11–15 | Bosque de cristal | Bloques rompibles | 10–30 |
| 16–20 | Biblioteca felina | Escaleras | 15–35 |
| 21–25 | Puerto de lluvia | Compartimentos | 18–40 |
| 26–30 | Cuevas luminosas | Secretos y techos parciales | 20–45 |
| 31–35 | Mercado nocturno | Combinación de obstáculos | 24–50 |
| 36–40 | Lago helado | Fricción reducida | 25–55 |
| 41–45 | Torres de tormenta | Rutas verticales complejas | 30–60 |
| 46–50 | Fortaleza de las gotas | Dominio combinado | 35–75 |

Los intervalos son objetivos de balance, no requisitos rígidos. Dentro de cada mundo: introducción, práctica, variación, combinación y examen. Alternar niveles intensos con otros de recuperación. Tiempo inicial sugerido: 60–120 s, ajustado con pruebas de juego.

## 7. Formato de datos JSON

Ejemplo completo de mapa estático; coordenadas en píxeles lógicos, rectángulos con origen superior izquierdo, gotas por centro, aparición por posición de pies.

```json
{
  "schemaVersion": 1,
  "id": "garden-003",
  "world": "garden",
  "stage": 3,
  "seed": 18301,
  "width": 960,
  "height": 600,
  "bounds": {"left": 0, "right": 960, "top": 48, "floor": 576},
  "timeLimitSec": 75,
  "background": {"assetId": "garden-dusk", "lighting": "dusk"},
  "playerSpawns": [{"x": 120, "y": 576}, {"x": 840, "y": 576}],
  "obstacles": [
    {"id": "p1", "type": "SOLID", "x": 360, "y": 336, "w": 240, "h": 24},
    {"id": "b1", "type": "BREAKABLE", "x": 600, "y": 336, "w": 48, "h": 24, "hp": 1},
    {"id": "l1", "type": "LADDER", "x": 432, "y": 336, "w": 24, "h": 240, "platformId": "p1"}
  ],
  "drops": [
    {"id": "d1", "type": "normal", "size": "L", "x": 240, "y": 160, "vx": 125, "vy": 0},
    {"id": "d2", "type": "normal", "size": "M", "x": 720, "y": 180, "vx": -155, "vy": 0}
  ],
  "lootTableId": "classic-basic",
  "rules": {"jump": false, "maxPlayers": 2, "friendlyFire": false}
}
```

Validar tipos, IDs únicos, referencias, números finitos, dimensiones positivas, límites, enum de tamaños y tipos, versión y compatibilidad de recursos. El suelo y las paredes son implícitos. Los sensores de escalera pueden solaparse con su plataforma asociada.

## 8. Generador procedural

Usar generación por plantillas con restricciones, no colocación aleatoria libre. Semilla y versión del generador deben reproducir el mismo JSON. Separar semilla geométrica y semilla de botín.

```text
for attempt in 0..99:
    rng = seededRng(seed, generatorVersion, attempt)
    template = chooseTemplate(world, difficulty, rng)
    map = buildArena(template)
    placePlatformsAndBarriers(map, rng)
    connectWalkableSurfacesWithLadders(map)
    placePlayerSpawns(map)
    placeDropsWithinBudget(map, rng)
    placeOptionalRewards(map, rng)
    if not validateGeometry(map): continue
    if not validateReachability(map): continue
    if not validateThreatSpawns(map): continue
    if not simulateAndTest(map): continue
    return map
return validatedFallback(template, difficulty)
```

Presupuesto de impactos `B = 15*XL + 7*L + 3*M + S`. Máximo teórico de gotas simultáneas `N = 8*XL + 4*L + 2*M + S`. Limitar N inicialmente a 40 en campaña; no truncar descendientes durante una partida. Densidad de obstáculos sólidos sugerida: 0–8% fácil, 8–15% medio, 15–22% difícil (área de unión de sólidos / área jugable). No usar densidad como única métrica.

## 9. Validación de jugabilidad

1. Geometría: sin solapamientos sólidos no autorizados ni elementos fuera de límites.
2. Aparición: hitboxes libres, soporte válido, separación entre jugadores y gotas. Simular 1,5 s iniciales y exigir una ruta de evasión razonable.
3. Navegación: construir grafo de superficies transitables, escaleras y caídas permitidas; verificar alcance desde cada aparición.
4. Disparo: calcular intervalos de X alcanzables y rayos verticales; detectar cámaras de gotas aisladas por sólidos. Considerar apertura de bloques rompibles en orden alcanzable.
5. Fragmentación: probar posiciones límite junto a esquinas, techos y pasillos; ningún descendiente puede perderse o quedar incrustado.
6. Simulación: ejecutar física con paso fijo y bots de evasión/disparo en varias semillas de botín, también sin mejoras. Registrar muertes, tiempo, gotas restantes y estados atascados.
7. Cooperativo: repetir para dos gatitos; ambos deben tener aparición válida y acceso al juego.
8. Revisión humana: aprobar legibilidad, dificultad y diversión. Un bot que supera el mapa aporta evidencia, no una prueba matemática de solvencia universal.

Rechazar mapas con cámaras inaccesibles, escaleras sin salida, aparición inevitablemente letal, dependencia de botín aleatorio, o gotas que permanecen atrapadas sin posibilidad de impacto. Si falla el generador, usar un mapa de respaldo aprobado.

## 10. Editor de niveles

- Capas: fondo, decoración, colisiones, escaleras, gotas, apariciones, botín, HUD.
- Herramientas: cuadrícula, selección, mover, duplicar, borrar, deshacer/rehacer, edición de propiedades.
- Vista de hitboxes, rutas de navegación, rayos de disparo y trayectorias simuladas.
- Importar/exportar JSON, generar por semilla, ejecutar validaciones, probar instantáneamente en modo 1P/2P.
- Mostrar errores con ID y coordenadas; impedir publicar mapas con errores críticos.
- Versionar mapas publicados para conservar repeticiones y clasificaciones.

## 11. Recursos gráficos y contrato de arte

Cada obstáculo tendrá SVG original o textura rasterizada desde SVG, fondo transparente, pivote superior izquierdo y dimensiones lógicas declaradas. Las gotas usarán pivote central y los gatitos pivote en los pies. Mantener el estilo cartoon del concepto de CANG. Las plataformas rompibles deben diferenciarse mediante grietas y silueta, no únicamente color. Las escaleras deben tener contraste suficiente. Los fondos no deben incorporar falsos obstáculos.

Nombres sugeridos: `tile-solid-wood.svg`, `tile-breakable-crystal.svg`, `tile-ladder.svg`, `tile-ice.svg`, `drop-normal-xl.svg`, `background-garden-dusk.svg`. La generación artística no debe alterar la geometría aprobada del JSON.

## 12. Criterios de aceptación del MVP

- Motor de pantalla única con cuatro tamaños de gotas y fragmentación completa.
- Cinco tipos clásicos de obstáculos funcionales, incluido hielo.
- Diez mapas manuales de referencia, seis arquetipos y generador reproducible.
- Editor con importación/exportación y validación de errores críticos.
- Pruebas automatizadas de colisiones, fragmentación, escalada, destrucción y determinismo.
- Al menos 100 semillas por arquetipo sometidas a validación automática; revisión humana de una muestra y de todos los mapas de campaña antes de publicar.
- Sin recursos gráficos ni mapas copiados directamente de Pang.

## 13. Fuentes y límites

- [Retro Danuart: Pang arcade, análisis y partida completa](https://retrodanuart.com/arcade/pang/).
- [Longplay arcade con índice de las 50 fases](https://www.youtube.com/watch?v=RRQ-8fxUQj0).
- [KiwiTrek: análisis de diseño y colisiones](https://github-wiki-see.page/m/KiwiTrek/PANG/wiki/Design), fuente secundaria de un proyecto de recreación.
- [PangGame: catálogo técnico de una recreación](https://github.com/vicboma1/PangGame), referencia secundaria, no código original.
- [Retro Gamer 113: retrospectiva, p. 41](https://electronicsandbooks.com/edt/manual/Magazine/R/Retro%20Gamer%20UK/113.pdf#page=41).
- [Games Database: ficha de Pang](https://www.games-db.com/Game/200302703/pang-world.html).

No se ha realizado inspección individual fotograma a fotograma de las 50 fases, extracción de ROM ni verificación experimental del generador. Las dimensiones, física, mundos, presupuestos, reglas de colisión y umbrales de aceptación son decisiones propuestas para CANG pendientes de implementación y aprobación.

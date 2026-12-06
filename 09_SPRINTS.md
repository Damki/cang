# Órdenes sucesivas para AI Studio
Pega cada orden por separado en el mismo proyecto. Antes de cada fase, inspecciona el código existente y conserva funcionalidades verificadas.
1. **Base y núcleo:** crea arquitectura 07, arena, personaje, escaleras, arpón, gotas, fragmentación, colisiones, salud, tiempo, victoria/derrota. Ejecuta pruebas físicas de 08. Entrega partida jugable.
2. **Mapas:** implementa 03, PRNG, obstáculos, 20 biomas, dificultad, validador, simulador y fallback. Ejecuta pruebas masivas y editor creativo.
3. **Combate completo:** implementa armas, power-ups, criaturas, minijefes, jefes y puntuación de 02. Comprueba límites de entidades y balance.
4. **Persistencia:** implementa 05, tres ranuras, snapshots exactos, backups, import/export y recuperación. Prueba interrupción y restauración.
5. **Progresión:** implementa 04, catálogo, XP, árbol, tienda, cosméticos, logros y desbloqueos; verifica transacciones y recompensas.
6. **Modos:** campaña infinita, supervivencia, contrarreloj, diarios y semanales, rankings locales. Verifica aislamiento de estados y semillas.
7. **Interfaz y recursos:** completa 06, pantallas, animaciones, audio, controles y traducciones. Comprueba navegación y accesibilidad.
8. **Entrega:** PWA, offline, optimización, debug, pruebas completas 08. Corrige fallos, genera README técnico y reporte de aceptación. Exporta proyecto completo con lockfile y recursos. No declares pruebas ejecutadas si no lo fueron.
Orden de auditoría final: compara cada una de las 72 decisiones con código y pruebas, enumera faltantes y corrige antes de cerrar.

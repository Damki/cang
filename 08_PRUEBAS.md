# Criterios de aceptación
- Física: árbol de tamaño 6 produce 63 impactos, 32 hojas; rebotes reproducibles; no atravesar sólidos a velocidad máxima; arpón colisiona por cable; división en bordes no pierde gotas; pausa congela todo.
- Generación: 1000 semillas distribuidas entre niveles 1, 5, 10, 25, 100, 1000; cero candidatos finales con spawn inválido, rutas obligatorias inaccesibles o presupuesto excedido; fallback probado. Misma semilla y versión producen mismo mapa. Simulación heurística y revisión manual de muestras.
- Persistencia: guardar/restaurar igualdad de estado de dominio, tres ranuras aisladas, migración, backup corrupto, import inválido, compra y recompensa idempotentes, cierre/reapertura offline.
- UI: navegar todas las pantallas, desbloquear personaje, equipar arma, comprar, completar tutorial, derrota/reintento, victoria, modos, editor, idiomas, controles multitouch, giro y resize.
- Rendimiento objetivo 60 FPS en escritorio y 30+ en móvil medio, medir con dispositivo real si disponible; no afirmar medición sin ejecutarla. Limitar partículas y memoria, probar 30 min de supervivencia.
- Build producción sin errores, sin peticiones runtime a servicios externos; prueba offline tras instalación. Reportar cada criterio PASS/FAIL/NO EJECUTADO con evidencia. No presentar como producción validada si quedan fallos críticos.

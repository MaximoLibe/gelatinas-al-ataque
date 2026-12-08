# Gelatinas al Ataque

Tower defense diario en un solo archivo HTML. Cada día hay un mapa nuevo, una regla especial y un grupo de torres disponibles, iguales para todos los jugadores.

## Cómo jugar

Abrí `index.html` en cualquier navegador. No necesita instalar nada.

- Ubicá torres al costado del camino y aguantá 40 rondas de gelatinas.
- Cada gelatina tiene capas: cada golpe le saca una.
- Cada torre elige un **modo de ataque** (3 niveles) y un **potenciador** (2 niveles).
- Árboles, rocas y colinas tapan la visión de las torres. Solo el Francotirador sube a las colinas.
- El Barco solo va en el agua.
- Hay 10 tipos de mapa: Camino largo, Barro y hielo, Dos entradas, Túneles, El Ocho, Portales, Islas, Cruce, Río y puente, y Espiral.

Atajos: teclas 1 a 5 para elegir torre, Espacio para empezar la ronda, F para cambiar la velocidad, Esc para cancelar.

## Novedades desde el 19/11/2026

Los mapas de antes de esa fecha se generan igual que siempre, así sus rankings siguen valiendo. Desde el 19/11:

- **Mapas nuevos:** Cruce (dos caminos que se cruzan), Río y puente (el Barco navega el río) y Espiral (termina en el centro).
- **Ambientes:** pradera, desierto (tormentas de arena que achican el alcance), nieve (más rápidas, pero el hielo dura más), volcán (lagos de lava y erupciones) y noche (se ve menos sin un Faro).
- **Torres nuevas:** Rayo (salta de gelatina en gelatina), Faro (mejora a las torres de alrededor) y Granja (da plata al terminar cada ronda). Cada día hay 5 de las 9.
- **Gelatinas nuevas:** Cometa (rapidísima), Voladora (vuela derecho, sin seguir el camino) y Curandera (devuelve capas a las de alrededor).
- **Eventos:** algunas rondas traen un caso especial: Fiebre del oro, Estampida, Niebla espesa, Lluvia de burbujas, Viento en contra o Lluvia de meteoros.
- **Tecnologías:** antes de la ronda 1 y después de las rondas 10, 20 y 30 se elige una mejora para toda la partida.
- **Reglas nuevas:** Inflación, Bandada, Hospital y descuentos para las torres nuevas.

## Novedades desde el 2/12/2026

Los mapas de antes se siguen generando igual. Desde el 2/12:

- **Ambientes nuevos:** Otoño (muchos más árboles, pero talarlos cuesta la mitad) y Pantano (las gelatinas van 8% más lentas, pero construir cuesta 8% más). Los ambientes rotan cada 9 días y los mapas cada 10, así la combinación cambia todo el tiempo.
- **12 tecnologías más (24 en total):** Cazarrecompensas, Munición doble, Filo, Cable de cobre, Bala pesada, Abono, Reciclaje, Muralla, Premio mayor, y tres con contra: Radar, Apuesta y Torres pesadas.
- **Reglas nuevas:** Día de pago, Sin devoluciones, Gigantes, Laboratorio (4 opciones de tecnología), Genios (una tecnología extra en la ronda 5), Leñadores y Turbo.
- **Eventos nuevos:** Cosecha, Turbo y Doble o nada. Los eventos salen un poco más seguido.

## Fiestas

Del 1/12 al 6/1 (según la fecha de la compu) el juego se decora: gorros de Papá Noel en las gelatinas, nieve, adornos en los árboles, luces en el menú y logo e ícono de la pestaña navideños. Es solo decoración: no cambia los mapas ni las reglas. Para verlo fuera de fecha se puede agregar `?navidad=1` al link (o `?navidad=0` para sacarlo).

## Notas

- El progreso y las estadísticas se guardan en el navegador.
- Si abrís el archivo directamente desde la compu (sin servidor), el ranking no se conecta.

## Ranking

La versión publicada en GitHub Pages guarda el ranking en Firebase (Firestore) con jugadores anónimos. Las reglas de seguridad están en `firestore.rules`: todos pueden leer el ranking y cada jugador solo puede escribir su propio puntaje.

Desde el 30/11/2026 cada mapa tiene su lista (`ranking/{día}/players/{jugador}`). Al empezar una partida se anota la hora de inicio del servidor, y un resultado solo entra si mejora el anterior y si pasó el tiempo mínimo para jugar esas rondas a velocidad ×4. El ranking anterior (`scores`) quedó de solo lectura y se sigue mostrando.

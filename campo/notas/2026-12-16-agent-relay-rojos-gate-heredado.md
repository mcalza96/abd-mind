# 2026-12-16 · agent-relay · ola de rojos del gate: no era la carga

- **Agente y skills usadas:** claude (Claude Code, PO de agent-relay); `abduccion` aplicada solo en la segunda vuelta
- **Pregunta:** por qué el gate de merge dio tantos rojos en el día (21 de 62) y por qué los pedidos tardaron tanto

## Lo sorprendente
Los mismos 8 tests (`fusionar_cli`, `fusionar_firma`) fallaban en entregas que no tocaban ese código, en ~1,3 s cada uno, todos con el mismo error («PR #7 ya no está abierta»), desde una hora concreta de la madrugada. Un fallo por carga no elige siempre los mismos tests ni falla rápido.

## Hipótesis
| Hipótesis | Familia | Qué predecía distinto | Resultado de la comprobación |
|---|---|---|---|
| Carga de la máquina (la obvia, la primera que di) | umbral | Fallos al azar, lentos (timeouts), repartidos entre tests | Refutada: siempre los mismos 8, rápidos, misma aserción |
| Carrera en `fusionar_cli` (segunda que di) | tiempo | Pasan aislados y fallan solo en paralelo | Refutada como causa: 8/8 pasan aislados y en la misma corrida fallaban todos |
| Main roto desde un merge | una decisión | Todo árbol basado en main posterior a cierto merge falla igual; los anteriores no | Confirmada: el merge gate G-4007 (#1886) fue rojo en sus dos corridas (8 fallos) y aun así se empujó a main a las 00:53 |
| Por qué entró rojo: «rojo heredado de la base» mal juzgado | una decisión (del código) | El log del gate muestra el aviso de herencia con base = fusión de la fila de adelante, no main | Confirmada: `aviso: rojo heredado de la base 79cb7eed…` en el log de #1887; esa base era la fusión aún sin veredicto de #1886 |
| Disco bajo (tarde) | medición | El gate interno rechaza con «disco bajo» | Confirmada para los rojos de la tarde (G-4049/50/52): «11.9 GB libres < 20 GB»; los mismos SHA pasaron al re-gatear |

## Evidencia
- Log de G-4007: `Summary [113.789s] 2911 tests run: 2903 passed, 8 failed` y `Summary [147.862s] 2909 tests run: 2901 passed, 8 failed`; fila de la cola: `estado: ok, veredicto F 79cb7eed…`.
- Libro del gate (`eventos.db`, `gate.finished`): fila `completa|…|79cb7eed…|rojo|[fusionar_cli…]|mergear` y la de `d63a90f7` (#1887) también `rojo`, ambas a las 03:53–03:55 UTC.
- `git log --first-parent origin/main`: `d63a90f7c` (#1887, padre `79cb7eed3`) y `79cb7eed3` (#1886, padre `2b47e5968`), ambos 00:53.
- Código: `merge_cadena::puerta_completa` aceptaba como heredado un rojo que también fallaba en la base, sin comprobar que la base estuviera en main.
- Reproducción: test nuevo `a_red_shared_with_an_unmerged_base_waits_and_pushes_nothing` falla sin el arreglo con «rojo heredado de la base…» y pasa con él (PR agent-relay #1924).

## Conclusión
Causa principal: la cola anticipada juzgó como heredado el rojo de una base que era la fusión sin veredicto de la fila de adelante; así entró a main la #1886 roja y main quedó rojo ~6,5 h, produciendo la ola nocturna y la tormenta de avisos «flaky». Causa secundaria (tarde): disco bajo real. Confianza alta (~0,9) para la nocturna: reproducida por test. Me haría cambiar: un rojo nocturno en un árbol basado en main anterior a 00:53.

## Predicciones
P-20261216-01

## Lo que aprendí del método
- Me quedé con la explicación más común (carga) sin escribir qué predecía; el dueño tuvo que pedir otra vuelta. Con el paso 4 de `abduccion` la comprobación barata que separaba (¿los fallos son siempre los mismos tests, desde una hora?) estaba a una consulta.
- Faltó la familia «una decisión» desde el inicio: en un sistema con cola de merge, «algo dejó pasar» es rival obligatoria ante rojos en masa.
- Las alertas automáticas («flaky: falló N corridas») son un instrumento que repite la misma fuente (P1): 75 avisos sobre los mismos árboles cuentan como una observación.
- Repaso de notas previas del dominio: había una sola (2026-11-22, no integrada a main); sin base acumulada se reevalúa de cero tras cada compactación.

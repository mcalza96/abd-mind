# 2026-12-29 · agentes de código · por qué vuelven a comprobar lo que responde una herramienta

- **Agente y skills usadas:** claude-code, abduccion y red-abductiva
- **Pregunta:** cómo lograr que un agente no rehaga la respuesta de una herramienta de análisis de código

## Lo sorprendente
Los agentes anuncian que van a comprobar la respuesta antes de recibirla: en 32 de 48 corridas guardadas (10 de 12, 8 de 12 y 14 de 24). Lo que dice la respuesta no puede causar un plan anterior a ella.

## Hipótesis
| Hipótesis | Familia | Qué predice distinto de la obvia (antes de mirar) | Resultado de la comprobación |
|---|---|---|---|
| Desconfía de lo que dice la respuesta (obvia) | — | — | refutada como causa del plan: se anuncia antes de la respuesta en 32 de 48; puede sumar después |
| El encargo de prueba lo exige: es una auditoría y se corrige lo que falte y lo que sobre | medición | en trabajo real vuelve a buscar en menos de 25 % de las consultas | sobrevive: 4 de 41 (10 %) en desarrollo real |
| Costumbre del modelo | tercero común | en trabajo real, 50 % o más | refutada como causa suficiente: el mismo modelo da 10 % en desarrollo y 59 % (17 consultas) en auditoría |
| Los textos de la herramienta mandan comprobar | decisión | el agente repite palabras de esos textos | sin comprobar: falta variar solo esos textos |
| No comprueba, termina la tarea | medición | lee lo listado y casi no busca de nuevo | no separada: leer es frecuente en todos los grupos (81–100 %) |

## Evidencia
- **decisiva:** consultas seguidas, en las 15 llamadas siguientes, por una búsqueda del mismo nombre en todo el repositorio. Desarrollo real 10 % (41 consultas, 24 sesiones); revisión real 37 % (623, 218 sesiones); auditoría de prueba, mismo modelo, 59 % (17, 3 corridas). Fuente: registros locales de las sesiones; primaria sin URL, no publicada.
- Frase típica antes de la respuesta: «I'll start by orienting on the five functions with mcview, then verify with direct code inspection».

## Conclusión
Pesa sobre todo el encargo: cuando la lista es la entrega, el agente planea comprobarla. Confianza 0,7. Desarrollo y auditoría difieren en más que el enunciado, y las muestras son chicas. La cambiaría una prueba que varíe solo el enunciado y no mueva el gasto.

## Predicciones
P-20261229-01, P-20261229-02

## Lo que aprendí del método
- El orden en el tiempo separó más que leer los motivos: una causa posterior al plan no puede explicarlo.
- Antes de corregir el producto conviene mirar si la conducta existe fuera del banco de pruebas.
- Error propio: la primera clasificación contó revisores como desarrolladores y daba 18 %. Y la medida de búsquedas no veía los analizadores guardados en archivos: hubo que contarlos aparte.
- La rival de que la palabra «orientar» suena a primer paso apareció después de mirar: no cuenta como predicha.
- La skill `abduccion` instalada en esta máquina no trae `version` y le faltan frases de la versión 1 del repositorio: las filas dicen 1, pero se usó esa copia anterior.

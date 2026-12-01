# Guía para el video (máximo 10 minutos)

No es un guion para leer: son las ideas que debes decir en cada bloque, con frases de ejemplo para que tengas por dónde arrancar. El enunciado pide explicar **decisiones de implementación**, no leer el código línea por línea. Apunta a 9:15 en total para tener margen.

El recorrido se hace en Colab, ejecutando las celdas a medida que las explicas. Los títulos de cada bloque son las secciones del cuaderno.

## Antes de grabar

- Abre el cuaderno en Colab y sube el zoom del navegador (Ctrl + `+`) para que el código se lea en el video.
- *Editar → Borrar todos los resultados*, para que las salidas aparezcan en vivo mientras grabas.
- *Entorno de ejecución → Desconectar y borrar el entorno de ejecución*, para arrancar limpio y que se vea que la carpeta `resultados` la crea el código.
- Ejecuta las celdas con Shift + Enter a medida que las explicas. La celda de la validación tarda unos segundos; sigue hablando mientras corre.
- Ten el PDF del reporte abierto para mostrar que los números coinciden.
- Haz un ensayo completo cronometrado. Si te pasas, recorta el bloque 4 (θ y σ), que también está en el reporte.

---

## 1. Presentación y objetivo (0:00 – 0:30)

**En pantalla:** la primera celda del cuaderno (el título).

**Qué decir:**
- Quién eres, la materia, la carrera.
- La pregunta: cuántas réplicas necesita Cóndor en los diez minutos después de abrir matrículas para que la probabilidad de saturarse sea menor del 5 %.
- El reporte dice *qué* se encontró; el video muestra *cómo*.

> "Hola, soy ___, de Ingeniería de Sistemas. Este es mi proyecto final de Procesos Estocásticos. La idea es decidir cuántas réplicas del servidor necesita Cóndor en los primeros diez minutos de matrículas para que la probabilidad de que se sature sea menor del 5 %. El tráfico lo modelé como un proceso de difusión y la decisión la tomé con Monte Carlo. Les voy a mostrar el código corriendo y las decisiones que tomé."

## 2. Librerías, parámetros y semillas (0:30 – 1:15)

**En pantalla:** ejecuta la celda de parámetros y luego, más abajo, la de "Semillas y gráficas".

**Qué decir:**
- Los parámetros están arriba como constantes y todos salen del enunciado; si quiero cambiar uno, lo cambio en un solo lugar.
- **Decisión:** semilla fija 2026 y `SeedSequence(SEMILLA).spawn(3)`: un generador independiente por parte. Además el generador se crea dentro de la celda de cada parte, así que si vuelvo a ejecutar una celda los números no cambian. Por eso los resultados del reporte se reproducen exactamente.

> "No uso un solo generador para todo: con `spawn` saco tres generadores independientes, uno por parte, y así cada parte es reproducible por sí sola, aunque la corra en otro orden."

## 3. El modelo del tráfico (1:15 – 2:45)

**En pantalla:** el texto con las ecuaciones y después la celda con `simular_ou`, señalando `a`, `b` y el ciclo.

**Qué decir:**
- λ(t) = m(t)·e^X(t). La exponencial evita tasas negativas y hace que el ruido sea proporcional al tráfico: cuando hay más gente, las oscilaciones son más grandes.
- La discretización de Euler–Maruyama, explicada con palabras: integro entre t_k y t_k + Δt, dejo la deriva constante en ese intervalo, y el incremento del browniano es una normal con varianza Δt, o sea √Δt por una normal estándar. Queda X_{k+1} = (1 − θΔt)·X_k + σ√Δt·Z_k. Eso son `a` y `b`.
- X_0 se toma de la distribución estacionaria N(0, σ²/2θ), así que la varianza debería ser 0,048 en cualquier instante. Eso es lo que verifico en la Parte 1.
- **Decisión:** el `for` va en el tiempo (6000 pasos) y en cada paso numpy actualiza las 1000 trayectorias a la vez. Es una matriz de 1000 × 6001, una trayectoria por fila.
- **Decisión:** `solo_final=True`. En la validación necesito 10^5 valores de X(600); guardar los caminos completos serían unos 4,8 GB, así que solo guardo el valor actual.

> "El ruido no se suma, se multiplica. Así la tasa nunca es negativa y las fluctuaciones crecen con el tráfico, que es lo que pasa en la realidad."

## 4. Parte 1: varianza, trayectorias, θ y σ (2:45 – 4:15)

**En pantalla:** ejecuta la celda de la Parte 1, luego la de la gráfica de trayectorias.

**Qué decir:**
- La varianza muestral se calcula entre trayectorias con `ddof=1`, en t = 300 y t = 600.
- Resultados: 0,04645 y 0,04794 frente a 0,048, errores de 3,2 % y 0,1 %. El error esperado de una varianza muestral es √(2/N) ≈ 4,5 %, y los dos están por debajo.
- **Decisión:** calculé la varianza estacionaria del esquema discreto, σ²/(θ(2 − θΔt)). Difiere de la teórica en 0,08 %, mucho menos que el error de muestreo, así que Δt = 0,1 s es suficiente.
- La gráfica: las trayectorias siguen la forma de m(t), pero se separan durante decenas de segundos, y dos de las cinco pasan el umbral de 4 réplicas.
- θ: qué tan rápido el tráfico vuelve a la curva base; 1/θ = 60 s es cuánto dura una ráfaga. σ: qué tan fuertes son los empujones, por ejemplo cuando muchos estudiantes entran o recargan al mismo tiempo. El efecto de duplicarlos lo muestro al final.

## 5. Validación de Monte Carlo (4:15 – 5:45)

**En pantalla:** el texto de la sección, la celda de la validación (tarda unos segundos) y la gráfica log-log.

**Qué decir:**
- Antes de usar Monte Carlo para decidir, lo pruebo en un caso con respuesta conocida: en t = 600, X es normal con varianza 0,048, entonces p = 1 − Φ(0,2/√0,048) = 0,1807. La Φ la escribí con `math.erf`, sin depender de scipy.
- Simulo 10^5 valores de X(600) y para cada N uso los primeros N de la misma muestra.
- **Decisión:** el intervalo de Wilson en vez del intervalo normal clásico. El clásico da ancho cero cuando p̂ = 0, y eso pasa justamente con muchas réplicas: que no se sature ninguna trayectoria no significa que la probabilidad sea cero.
- Resultados: p queda dentro del intervalo en los cinco casos. La semiamplitud tiene pendiente −0,48 y el error −0,51, los dos cerca de −1/2. El error sube en N = 1000 porque es una sola muestra, pero la tendencia es clara.
- La recta punteada es 1,96·√(p(1 − p)/N), la semiamplitud teórica, que es proporcional a 1/√N.

> "Lo que dice la pendiente −1/2 es que para tener un error diez veces menor necesito cien veces más simulaciones. Por eso Monte Carlo es confiable pero caro."

## 6. Parte 2: saturación y número de réplicas (5:45 – 7:45)

**En pantalla:** la función `metricas_saturacion` (sección de herramientas de Monte Carlo) y luego ejecuta la celda de la Parte 2 para mostrar la tabla.

**Qué decir:**
- Cada réplica atiende 10 peticiones/s y se satura sobre el 80 %, o sea que con c réplicas el umbral es 8c.
- **Decisión:** números aleatorios comunes. Uso las mismas 1000 trayectorias para todos los c. Así las diferencias entre filas se deben solo a c y no al azar de simulaciones distintas.
- Las tres métricas: `any` dice si hubo saturación en algún instante; el tiempo es cuántos pasos estuvo por encima, por Δt; las peticiones son la suma de la parte positiva de λ − 8c, por Δt. Son sumas de Riemann por la izquierda, con error del orden de Δt, despreciable aquí.
- Intervalos: Wilson para la probabilidad y x̄ ± 1,96·s/√N para las medias.
- Señala las filas c = 6 y c = 7: el intervalo de la media da extremos negativos. Es porque casi todas las trayectorias aportan cero y la aproximación normal falla. Por eso la decisión se toma con Wilson.
- **Decisión:** la regla usa el extremo superior del intervalo, no la estimación puntual. Es la opción conservadora.
- c = 5: 0,112 con intervalo [0,094; 0,133], no cumple. c = 6: 0,019 con intervalo [0,012; 0,029], cumple. Entonces, **6 réplicas**.

## 7. Análisis determinista y efecto de θ y σ (7:45 – 8:45)

**En pantalla:** ejecuta la celda de la comparación determinista y la de "¿Qué pasa si se duplican θ o σ?".

**Qué decir:**
- Sin ruido, λ = m(t) y el pico es 25. Basta con 8c > 25, o sea c = ⌈25/8⌉ = 4.
- Pero con 4 réplicas la probabilidad real de saturación es 0,472: casi una de cada dos aperturas.
- La razón: la saturación depende del **máximo** de λ en los diez minutos, no de su valor típico. El pico de λ en cada trayectoria tiene mediana 31,6 y percentil 95 de 43,5 peticiones/s, muy por encima de 25.
- Si duplico θ, la varianza baja a la mitad y con 4 réplicas la probabilidad pasa de 0,472 a 0,387. Si duplico σ, la varianza se multiplica por 4 y con 6 réplicas la probabilidad sube a 0,408. El sistema es mucho más sensible a σ porque la varianza va como σ²/θ.

> "El análisis determinista dimensiona para el tráfico promedio, pero lo que tumba el servidor son las fluctuaciones. Para controlar un riesgo hay que modelar la distribución, no solo la media."

## 8. Cierre (8:45 – 9:15)

**En pantalla:** el panel de archivos de Colab con la carpeta `resultados`, y el reporte al lado.

> "En resumen, recomiendo 6 réplicas, con una probabilidad de saturación de 0,019 y un intervalo de Wilson de 0,012 a 0,029. Con la semilla fija, las figuras y tablas que quedan en `resultados` son las mismas del reporte. Gracias."

---

## Si te preguntan algo después

- **¿Por qué Euler–Maruyama y no la solución exacta del OU?** Porque es el método general que pide el enunciado, y con Δt = 0,1 s su sesgo en la varianza es de 0,08 %.
- **¿Por qué bastan 1000 trayectorias?** Con N = 1000, la semiamplitud de Wilson para c = 6 es de unos ±0,009, y el extremo superior (0,029) queda bien lejos de 0,05. Para c = 5 todo el intervalo está por encima de 0,05. La decisión no cambia por el error de Monte Carlo.
- **¿Por qué la misma muestra para todos los c?** Números aleatorios comunes: comparo réplicas en igualdad de condiciones y las métricas quedan monótonas en c.
- **¿Qué es dB_t?** El incremento del movimiento browniano en un intervalo dt: normal con media 0 y varianza dt, independiente de lo anterior. Por eso la ecuación no tiene una única solución, sino un proceso aleatorio.

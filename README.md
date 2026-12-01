# Simulación de la carga del portal Cóndor

Proyecto final de **Procesos Estocásticos**, Ingeniería de Sistemas, Universidad Distrital Francisco José de Caldas.

El objetivo es decidir cuántas réplicas del servidor necesita el portal de inscripciones Cóndor durante los diez minutos posteriores a la apertura de matrículas, de modo que la probabilidad de que el sistema se sature en algún momento sea menor del 5 %.

El tráfico se modela como

$$\lambda(t) = m(t)\,e^{X(t)}, \qquad dX_t = -\theta X_t\,dt + \sigma\,dB_t,$$

donde $m(t)$ es la curva base de peticiones y $X(t)$ es un proceso de Ornstein–Uhlenbeck que se simula con Euler–Maruyama ($\Delta t = 0{,}1$ s). La decisión se toma con simulación de Monte Carlo.

## Cómo ejecutarlo

Todo el código está en el cuaderno `simulacion_condor.ipynb`, con la explicación de cada parte entre las celdas.

**En Google Colab:** *Archivo → Subir cuaderno*, se escoge `simulacion_condor.ipynb` y luego *Entorno de ejecución → Ejecutar todas*. No hay que instalar nada.

**En local:** con Python 3.10 o superior,

```powershell
pip install -r requirements.txt
jupyter notebook simulacion_condor.ipynb
```

La ejecución completa tarda menos de un minuto; la parte más lenta es la validación, que simula $10^5$ trayectorias. La semilla está fija (`SEMILLA = 2026`), así que cada ejecución produce exactamente los mismos números y figuras del reporte.

## Qué hace el cuaderno

1. **Parte 1.** Simula 1000 trayectorias de $X(t)$, compara la varianza muestral en $t = 300$ s y $t = 600$ s con la varianza estacionaria $\sigma^2/(2\theta)$ y grafica cinco trayectorias de $\lambda(t)$.
2. **Validación.** Estima $P(X(600) > 0{,}2)$, que tiene valor exacto conocido, para $N = 10, \dots, 10^5$ y revisa que el error baje como $1/\sqrt{N}$.
3. **Parte 2.** Para $c = 2, \dots, 7$ réplicas estima la probabilidad de saturación (intervalo de Wilson), el tiempo en saturación y las peticiones por encima del umbral (intervalo $\bar x \pm 1{,}96\,s/\sqrt{N}$), y escoge el menor $c$ cuyo extremo superior de Wilson es menor que 0,05.
4. **Comparación y sensibilidad.** Compara con el número de réplicas que daría un análisis sin ruido y repite la simulación duplicando $\theta$ y luego $\sigma$.

## Resultados

Todo se guarda en `resultados/`:

| Archivo | Contenido |
|---|---|
| `fig1_trayectorias.pdf` / `.png` | Cinco trayectorias de $\lambda(t)$ sobre $m(t)$ |
| `fig2_validacion.pdf` / `.png` | Error y semiamplitud frente a $N$ en escala log-log |
| `validacion_montecarlo.csv` | Estimaciones e intervalos de la validación |
| `metricas_replicas.csv` | Métricas de saturación por número de réplicas |

Resultado principal: se necesitan **6 réplicas** (probabilidad de saturación 0,019, IC 95 % de Wilson [0,012; 0,029]). Un análisis que solo mira el pico de $m(t)$ recomendaría 4, pero con 4 réplicas la probabilidad de saturación es 0,472.

## Estructura

```
simulacion_condor.ipynb   cuaderno con todo el código y su explicación
requirements.txt          dependencias (numpy, matplotlib y pandas)
resultados/               figuras y tablas generadas
reporte/                  fuente LaTeX del reporte (main.tex y figuras)
```

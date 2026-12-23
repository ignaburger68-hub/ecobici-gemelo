# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 16:34 (hora de Ciudad de México).

## Último pronóstico: 23/12 16:34 a 17:34

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.8 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.98 | 0.00 | 1-7 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.98 | 17-20 |
| 117 Londres-Nápoles | 28 / 28 | 0.00 | 0.93 | 18-27 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.70 | 0.00 | 0-7 |
| 031 Hamburgo - Insurgentes | 30 / 33 | 0.00 | 0.61 | 23-32 |
| 116 Londres-Roma | 2 / 23 | 0.52 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.42 | 0.01 | 0-9 |
| 029 Reforma - Bucareli | 23 / 33 | 0.00 | 0.36 | 24-33 |
| 086 Sullivan-Insurgentes | 5 / 17 | 0.04 | 0.35 | 7-17 |
| 085 Rosas Moreno - Sullivan | 3 / 14 | 0.29 | 0.01 | 1-9 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 260 (19/20) a 041 (2/30)
2. Llevar **11 bicis** de 031 (30/33) a 116 (2/23)
3. Llevar **10 bicis** de 117 (28/28) a 263 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2612 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.185 | 0.107 |
| Persistencia | 0.181 | 0.095 |
| Persistencia 0/1 | 0.181 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

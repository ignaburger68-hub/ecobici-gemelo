# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 15:53 (hora de Ciudad de México).

## Último pronóstico: 30/12 15:53 a 16:53

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.99 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.98 | 20-23 |
| 031 Hamburgo - Insurgentes | 35 / 35 | 0.00 | 0.96 | 25-34 |
| 041 Reforma - Av. de la Repúblic | 1 / 27 | 0.89 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 1 / 28 | 0.71 | 0.00 | 1-8 |
| 259 Tómas Alva Edison-Ponciano A | 21 / 23 | 0.00 | 0.69 | 19-23 |
| 115 Roma-Dinamarca | 2 / 23 | 0.65 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.46 | 10-15 |
| 117 Londres-Nápoles | 28 / 30 | 0.00 | 0.46 | 22-29 |
| 010 Reforma - Ramírez | 3 / 27 | 0.46 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 114 (23/23) a 041 (1/27)
2. Llevar **12 bicis** de 031 (35/35) a 256 (0/23)
3. Llevar **10 bicis** de 259 (21/23) a 115 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3107 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.175 | 0.107 |
| Persistencia | 0.164 | 0.089 |
| Persistencia 0/1 | 0.164 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

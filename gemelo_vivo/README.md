# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 09:38 (hora de Ciudad de México).

## Último pronóstico: 23/12 09:38 a 10:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.2 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.90 | 8-11 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.88 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 28 / 30 | 0.00 | 0.86 | 27-30 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 26 | 0.79 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 1 / 32 | 0.74 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 3 / 32 | 0.43 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 2 / 28 | 0.42 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 3 / 21 | 0.40 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 12 / 15 | 0.00 | 0.37 | 9-15 |
| 118 Liverpool-Dinamarca | 16 / 19 | 0.00 | 0.32 | 13-19 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 117 (28/30) a 086 (1/17)
2. Llevar **7 bicis** de 048 (10/11) a 270 (1/32)
3. Llevar **6 bicis** de 012 (12/15) a 259 (1/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2583 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.186 | 0.107 |
| Persistencia | 0.182 | 0.095 |
| Persistencia 0/1 | 0.182 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

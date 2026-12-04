# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 06:59 (hora de Ciudad de México).

## Último pronóstico: 04/12 06:59 a 07:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.9 °C** · sin lluvia · viento 0 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 107-108 Tolsa-Balderas | 3 / 3 | 0.98 | 0.90 | 0-2 |
| 263 Sadi Carnot - Gómez Farias | 2 / 27 | 0.83 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.76 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 5 / 15 | 0.65 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.65 | 6-11 |
| 085 Rosas Moreno - Sullivan | 11 / 13 | 0.00 | 0.60 | 6-13 |
| 012 Río Lerma - Villalongín | 10 / 13 | 0.00 | 0.60 | 7-13 |
| 256 Gómez Farías-Sadi Carnot | 7 / 20 | 0.40 | 0.00 | 0-8 |
| 270 De la República-Ponciano Arr | 24 / 28 | 0.00 | 0.38 | 20-28 |
| 555 Ribera de San Cosme - Insurg | 15 / 35 | 0.31 | 0.00 | 0-13 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 012 (10/13) a 263 (2/27)
2. Llevar **6 bicis** de 085 (11/13) a 086 (5/15)
3. Llevar **14 bicis** de 270 (24/28) a 041 (1/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1226 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.043 |
| Sin resincronizar | 0.222 | 0.092 |
| Persistencia | 0.225 | 0.077 |
| Persistencia 0/1 | 0.225 | 0.077 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 14:54 (hora de Ciudad de México).

## Último pronóstico: 23/12 14:54 a 15:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.9 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 27 / 27 | 0.00 | 0.99 | 23-27 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.99 | 5-11 |
| 008 Reforma - General Prim | 1 / 16 | 0.89 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 3 / 21 | 0.69 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 8 / 25 | 0.55 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 4 / 30 | 0.49 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 3 / 15 | 0.45 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 5 / 14 | 0.40 | 0.00 | 0-7 |
| 259 Tómas Alva Edison-Ponciano A | 3 / 26 | 0.30 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 117 (27/27) a 008 (1/16)
2. Llevar **7 bicis** de 048 (11/11) a 115 (8/25)
3. Llevar **7 bicis** de 260 (12/20) a 020 (3/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2605 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

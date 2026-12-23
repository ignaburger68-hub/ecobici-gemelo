# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 15:23 (hora de Ciudad de México).

## Último pronóstico: 23/12 15:22 a 16:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.9 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 28 / 28 | 0.00 | 0.99 | 22-28 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.99 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 34 / 34 | 0.00 | 0.99 | 27-34 |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.98 | 6-11 |
| 115 Roma-Dinamarca | 2 / 24 | 0.89 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.64 | 0.00 | 1-8 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 26 | 0.57 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 3 / 30 | 0.55 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 031 (34/34) a 115 (2/24)
2. Llevar **11 bicis** de 117 (28/28) a 008 (0/16)
3. Llevar **6 bicis** de 048 (11/11) a 012 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2607 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

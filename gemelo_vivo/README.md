# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 12:59 (hora de Ciudad de México).

## Último pronóstico: 10/12 12:58 a 13:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.1 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 1 / 31 | 0.95 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 30 / 30 | 0.00 | 0.95 | 21-30 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.92 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 22 / 23 | 0.00 | 0.89 | 19-23 |
| 119 Turín-Abraham González | 25 / 26 | 0.00 | 0.82 | 21-26 |
| 026 Reforma - Versalles | 13 / 14 | 0.00 | 0.71 | 9-14 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.60 | 8-15 |
| 010 Reforma - Ramírez | 4 / 24 | 0.60 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 3 / 19 | 0.58 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 3 / 9 | 0.45 | 0.05 | 0-6 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 119 (25/26) a 555 (1/31)
2. Llevar **14 bicis** de 114 (22/23) a 041 (1/31)
3. Llevar **12 bicis** de 117 (30/30) a 010 (4/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1683 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.210 | 0.095 |
| Persistencia | 0.208 | 0.084 |
| Persistencia 0/1 | 0.208 | 0.084 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

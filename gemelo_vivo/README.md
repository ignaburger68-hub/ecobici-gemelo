# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 13:50 (hora de Ciudad de México).

## Último pronóstico: 16/12 13:50 a 14:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.5 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.98 | 14-19 |
| 116 Londres-Roma | 21 / 22 | 0.00 | 0.87 | 16-22 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.83 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 3 / 24 | 0.75 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 1 / 13 | 0.74 | 0.05 | 1-10 |
| 026 Reforma - Versalles | 2 / 12 | 0.70 | 0.01 | 0-6 |
| 117 Londres-Nápoles | 27 / 28 | 0.00 | 0.65 | 19-27 |
| 010 Reforma - Ramírez | 4 / 23 | 0.63 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 3 / 30 | 0.58 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 2 / 21 | 0.58 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 118 (19/19) a 041 (3/24)
2. Llevar **11 bicis** de 116 (21/22) a 010 (4/23)
3. Llevar **11 bicis** de 117 (27/28) a 263 (1/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2101 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.197 | 0.093 |
| Persistencia 0/1 | 0.197 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

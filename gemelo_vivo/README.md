# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 13:56 (hora de Ciudad de México).

## Último pronóstico: 23/12 13:56 a 14:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**24.2 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 27 / 28 | 0.00 | 0.88 | 25-28 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.85 | 8-14 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.60 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 9 / 11 | 0.00 | 0.60 | 6-11 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 26 | 0.60 | 0.00 | 0-7 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.59 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 10 / 13 | 0.00 | 0.47 | 7-13 |
| 114 Lucerna-Abraham González | 19 / 22 | 0.00 | 0.38 | 15-22 |
| 003 Reforma - Insurgentes | 3 / 29 | 0.35 | 0.00 | 0-7 |
| 555 Ribera de San Cosme - Insurg | 3 / 35 | 0.35 | 0.00 | 2-12 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 117 (27/28) a 041 (2/29)
2. Llevar **7 bicis** de 113 (13/14) a 259 (1/26)
3. Llevar **5 bicis** de 048 (9/11) a 003 (3/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2601 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.049 |
| Sin resincronizar | 0.186 | 0.107 |
| Persistencia | 0.181 | 0.095 |
| Persistencia 0/1 | 0.181 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

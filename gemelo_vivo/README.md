# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 13:58 (hora de Ciudad de México).

## Último pronóstico: 10/12 13:58 a 14:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.7 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 1.00 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.99 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 19 | 0.98 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 13 / 14 | 0.00 | 0.83 | 10-14 |
| 048 Independencia - Azueta | 1 / 7 | 0.82 | 0.10 | 0-5 |
| 113 General Prim-Versalles | 12 / 14 | 0.01 | 0.62 | 7-14 |
| 086 Sullivan-Insurgentes | 9 / 12 | 0.02 | 0.51 | 5-12 |
| 116 Londres-Roma | 16 / 20 | 0.00 | 0.50 | 12-20 |
| 555 Ribera de San Cosme - Insurg | 3 / 31 | 0.50 | 0.00 | 1-10 |
| 031 Hamburgo - Insurgentes | 31 / 34 | 0.00 | 0.47 | 25-34 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 026 (13/14) a 041 (0/31)
2. Llevar **11 bicis** de 119 (19/26) a 256 (0/19)
3. Llevar **9 bicis** de 116 (16/20) a 263 (0/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1687 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.210 | 0.095 |
| Persistencia | 0.207 | 0.084 |
| Persistencia 0/1 | 0.207 | 0.084 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

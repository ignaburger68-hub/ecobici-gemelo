# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 13:29 (hora de Ciudad de México).

## Último pronóstico: 24/12 13:29 a 14:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 31 / 32 | 0.00 | 0.82 | 27-32 |
| 114 Lucerna-Abraham González | 1 / 22 | 0.79 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.76 | 24-27 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.76 | 6-11 |
| 010 Reforma - Ramírez | 2 / 26 | 0.61 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 2 / 14 | 0.44 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 4 / 31 | 0.39 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 11 / 15 | 0.00 | 0.30 | 7-14 |
| 031 Hamburgo - Insurgentes | 5 / 37 | 0.30 | 0.00 | 2-11 |
| 116 Londres-Roma | 4 / 23 | 0.28 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 270 (31/32) a 114 (1/22)
2. Llevar **5 bicis** de 048 (10/11) a 010 (2/26)
3. Llevar **14 bicis** de 259 (26/27) a 041 (4/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2670 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.049 |
| Sin resincronizar | 0.183 | 0.107 |
| Persistencia | 0.177 | 0.095 |
| Persistencia 0/1 | 0.177 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 13:15 (hora de Ciudad de México).

## Último pronóstico: 24/12 13:15 a 14:15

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
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.98 | 6-11 |
| 270 De la República-Ponciano Arr | 31 / 32 | 0.00 | 0.81 | 27-32 |
| 010 Reforma - Ramírez | 2 / 26 | 0.62 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.58 | 0.00 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 27 | 0.00 | 0.54 | 22-27 |
| 041 Reforma - Av. de la Repúblic | 3 / 31 | 0.52 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 2 / 14 | 0.44 | 0.00 | 0-6 |
| 116 Londres-Roma | 3 / 23 | 0.38 | 0.00 | 0-8 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.34 | 0.00 | 1-7 |
| 119 Turín-Abraham González | 3 / 28 | 0.31 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 048 (11/11) a 041 (3/31)
2. Llevar **12 bicis** de 270 (31/32) a 010 (2/26)
3. Llevar **10 bicis** de 259 (25/27) a 114 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2669 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

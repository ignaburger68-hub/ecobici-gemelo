# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 13:01 (hora de Ciudad de México).

## Último pronóstico: 24/12 13:00 a 14:00

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.99 | 6-11 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.67 | 23-27 |
| 116 Londres-Roma | 2 / 23 | 0.65 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 31 / 33 | 0.00 | 0.54 | 28-33 |
| 012 Río Lerma - Villalongín | 12 / 15 | 0.00 | 0.54 | 9-15 |
| 113 General Prim-Versalles | 1 / 14 | 0.47 | 0.01 | 1-9 |
| 041 Reforma - Av. de la Repúblic | 4 / 31 | 0.46 | 0.00 | 0-7 |
| 119 Turín-Abraham González | 2 / 29 | 0.45 | 0.00 | 1-8 |
| 026 Reforma - Versalles | 3 / 14 | 0.29 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 3 / 23 | 0.27 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 048 (11/11) a 116 (2/23)
2. Llevar **12 bicis** de 259 (26/27) a 041 (4/31)
3. Llevar **6 bicis** de 012 (12/15) a 119 (2/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2668 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

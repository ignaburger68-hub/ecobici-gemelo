# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 16:50 (hora de Ciudad de México).

## Último pronóstico: 19/12 16:50 a 17:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 003 Reforma - Insurgentes | 0 / 31 | 0.98 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.97 | 6-11 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.97 | 9-15 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.97 | 9-15 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.85 | 0.00 | 0-5 |
| 116 Londres-Roma | 21 / 22 | 0.00 | 0.83 | 16-22 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.81 | 23-27 |
| 010 Reforma - Ramírez | 2 / 24 | 0.68 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 27 / 29 | 0.00 | 0.67 | 22-29 |
| 026 Reforma - Versalles | 2 / 15 | 0.51 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 116 (21/22) a 003 (0/31)
2. Llevar **7 bicis** de 048 (11/11) a 041 (1/29)
3. Llevar **12 bicis** de 259 (26/27) a 010 (2/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2329 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

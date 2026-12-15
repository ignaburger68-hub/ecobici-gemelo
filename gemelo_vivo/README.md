# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 12:55 (hora de Ciudad de México).

## Último pronóstico: 15/12 12:55 a 13:55

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 1.00 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 24 | 0.98 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.98 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 1 / 20 | 0.91 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 28 / 29 | 0.00 | 0.87 | 25-29 |
| 113 General Prim-Versalles | 10 / 12 | 0.00 | 0.85 | 8-12 |
| 116 Londres-Roma | 21 / 22 | 0.00 | 0.82 | 15-22 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 27 | 0.78 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.77 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 8 / 9 | 0.06 | 0.77 | 2-9 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 098 (28/29) a 041 (0/27)
2. Llevar **8 bicis** de 113 (10/12) a 010 (0/24)
3. Llevar **11 bicis** de 116 (21/22) a 270 (0/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2026 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.199 | 0.101 |
| Persistencia | 0.199 | 0.091 |
| Persistencia 0/1 | 0.199 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

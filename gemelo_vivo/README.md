# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 12:41 (hora de Ciudad de México).

## Último pronóstico: 15/12 12:40 a 13:40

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
| 003 Reforma - Insurgentes | 0 / 31 | 1.00 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.99 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 27 | 0.99 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 0 / 13 | 0.99 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 0 / 22 | 0.98 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 2 / 24 | 0.91 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 1 / 19 | 0.84 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.82 | 0.00 | 0-2 |
| 116 Londres-Roma | 21 / 22 | 0.00 | 0.82 | 16-22 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 116 (21/22) a 041 (0/27)
2. Llevar **18 bicis** de 098 (27/29) a 270 (0/31)
3. Llevar **7 bicis** de 113 (10/13) a 003 (0/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2025 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

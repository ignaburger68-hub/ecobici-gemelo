# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 12:26 (hora de Ciudad de México).

## Último pronóstico: 15/12 12:26 a 13:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.1 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 24 | 1.00 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 0 / 13 | 0.99 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 0 / 31 | 0.99 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 27 | 0.99 | 0.00 | 0-3 |
| 112 Av. Morelos-Abraham González | 0 / 22 | 0.98 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 27 | 0.98 | 0.00 | 0-2 |
| 117 Londres-Nápoles | 28 / 28 | 0.00 | 0.97 | 19-27 |
| 270 De la República-Ponciano Arr | 1 / 32 | 0.94 | 0.00 | 0-5 |
| 107-108 Tolsa-Balderas | 1 / 58 | 0.92 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 116 (21/22) a 010 (0/24)
2. Llevar **15 bicis** de 117 (28/28) a 041 (1/27)
3. Llevar **8 bicis** de 113 (11/13) a 270 (1/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2024 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

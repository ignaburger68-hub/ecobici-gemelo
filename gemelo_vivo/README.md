# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 14:17 (hora de Ciudad de México).

## Último pronóstico: 26/12 14:17 a 15:17

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 14 / 15 | 0.00 | 0.78 | 11-15 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.62 | 16-21 |
| 048 Independencia - Azueta | 9 / 11 | 0.01 | 0.60 | 5-11 |
| 041 Reforma - Av. de la Repúblic | 2 / 32 | 0.57 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.52 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 2 / 25 | 0.45 | 0.00 | 0-7 |
| 555 Ribera de San Cosme - Insurg | 31 / 35 | 0.00 | 0.32 | 25-34 |
| 008 Reforma - General Prim | 3 / 17 | 0.28 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 3 / 17 | 0.25 | 0.00 | 1-10 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 012 (14/15) a 118 (0/19)
2. Llevar **10 bicis** de 260 (19/21) a 041 (2/32)
3. Llevar **4 bicis** de 048 (9/11) a 115 (2/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2815 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

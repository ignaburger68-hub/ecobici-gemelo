# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 09:58 (hora de Ciudad de México).

## Último pronóstico: 26/12 09:58 a 10:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 1 / 22 | 0.71 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.70 | 0.00 | 2-13 |
| 116 Londres-Roma | 21 / 23 | 0.00 | 0.64 | 18-23 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.56 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 2 / 17 | 0.36 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 10 / 14 | 0.00 | 0.24 | 8-14 |
| 115 Roma-Dinamarca | 19 / 25 | 0.00 | 0.13 | 17-24 |
| 020 Reforma- Río Támesis | 5 / 22 | 0.12 | 0.00 | 2-13 |
| 260 Av. Juárez-Balderas | 4 / 19 | 0.10 | 0.00 | 2-12 |
| 048 Independencia - Azueta | 5 / 11 | 0.01 | 0.09 | 3-10 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 116 (21/23) a 041 (1/32)
2. Llevar **5 bicis** de 012 (10/14) a 112 (1/22)
3. Llevar **7 bicis** de 115 (19/25) a 114 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2797 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

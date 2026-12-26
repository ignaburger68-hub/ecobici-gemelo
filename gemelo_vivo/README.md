# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 13:05 (hora de Ciudad de México).

## Último pronóstico: 26/12 13:05 a 14:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 24 | 0.99 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.98 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.97 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.68 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.58 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 12 / 13 | 0.00 | 0.57 | 8-13 |
| 086 Sullivan-Insurgentes | 3 / 17 | 0.45 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 11 / 13 | 0.00 | 0.30 | 8-13 |
| 003 Reforma - Insurgentes | 4 / 29 | 0.20 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 4 / 11 | 0.16 | 0.01 | 1-7 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 012 (12/13) a 041 (0/31)
2. Llevar **6 bicis** de 085 (11/13) a 115 (0/24)
3. Llevar **11 bicis** de 555 (24/32) a 118 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2810 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

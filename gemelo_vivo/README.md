# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 14:03 (hora de Ciudad de México).

## Último pronóstico: 26/12 14:03 a 15:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 2 / 17 | 0.57 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 3 / 31 | 0.56 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 2 / 25 | 0.53 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 12 / 14 | 0.00 | 0.45 | 9-14 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.38 | 0.00 | 0-7 |
| 450 Ramos Arizpe- Av México Teno | 4 / 30 | 0.30 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 3 / 23 | 0.24 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 4 / 16 | 0.23 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 6 / 10 | 0.11 | 0.20 | 1-9 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 012 (12/14) a 118 (0/19)
2. Llevar **11 bicis** de 555 (27/32) a 041 (3/31)
3. Llevar **4 bicis** de 085 (9/13) a 086 (2/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2814 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

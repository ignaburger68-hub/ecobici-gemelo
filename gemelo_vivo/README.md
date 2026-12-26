# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 14:46 (hora de Ciudad de México).

## Último pronóstico: 26/12 14:46 a 15:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.98 | 6-11 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.97 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 0 / 24 | 0.97 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.97 | 0.00 | 1-6 |
| 012 Río Lerma - Villalongín | 14 / 15 | 0.00 | 0.76 | 10-15 |
| 555 Ribera de San Cosme - Insurg | 33 / 35 | 0.00 | 0.69 | 28-35 |
| 008 Reforma - General Prim | 2 / 16 | 0.42 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 3 / 23 | 0.27 | 0.00 | 1-8 |
| 260 Av. Juárez-Balderas | 15 / 21 | 0.00 | 0.21 | 12-21 |
| 113 General Prim-Versalles | 10 / 15 | 0.00 | 0.13 | 7-14 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 555 (33/35) a 041 (0/31)
2. Llevar **6 bicis** de 048 (11/11) a 115 (0/24)
3. Llevar **7 bicis** de 012 (14/15) a 118 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2817 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

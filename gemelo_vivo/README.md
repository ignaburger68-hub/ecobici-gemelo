# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 10:12 (hora de Ciudad de México).

## Último pronóstico: 26/12 10:12 a 11:12

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.75 | 0.00 | 1-13 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.72 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.67 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 10 / 13 | 0.00 | 0.36 | 8-13 |
| 020 Reforma- Río Támesis | 5 / 22 | 0.11 | 0.00 | 2-12 |
| 115 Roma-Dinamarca | 18 / 24 | 0.00 | 0.09 | 15-22 |
| 026 Reforma - Versalles | 6 / 14 | 0.06 | 0.04 | 2-11 |
| 260 Av. Juárez-Balderas | 6 / 20 | 0.06 | 0.01 | 3-14 |
| 048 Independencia - Azueta | 4 / 11 | 0.04 | 0.03 | 2-9 |
| 086 Sullivan-Insurgentes | 10 / 17 | 0.00 | 0.04 | 7-14 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 012 (10/13) a 041 (1/32)
2. Llevar **9 bicis** de 115 (18/24) a 112 (1/23)
3. Llevar **7 bicis** de 270 (20/33) a 114 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2798 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

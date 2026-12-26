# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 10:41 (hora de Ciudad de México).

## Último pronóstico: 26/12 10:41 a 11:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 0 / 11 | 0.97 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.68 | 0.00 | 1-12 |
| 260 Av. Juárez-Balderas | 14 / 20 | 0.00 | 0.26 | 11-20 |
| 012 Río Lerma - Villalongín | 9 / 13 | 0.00 | 0.14 | 6-12 |
| 026 Reforma - Versalles | 6 / 14 | 0.08 | 0.02 | 2-10 |
| 020 Reforma- Río Támesis | 8 / 22 | 0.06 | 0.01 | 3-14 |
| 003 Reforma - Insurgentes | 5 / 28 | 0.05 | 0.00 | 2-9 |
| 115 Roma-Dinamarca | 6 / 23 | 0.04 | 0.00 | 2-10 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 260 (14/20) a 112 (0/23)
2. Llevar **11 bicis** de 098 (20/31) a 041 (2/31)
3. Llevar **9 bicis** de 107-108 (19/58) a 114 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2800 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

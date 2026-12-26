# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 11:39 (hora de Ciudad de México).

## Último pronóstico: 26/12 11:39 a 12:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 112 Av. Morelos-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.96 | 0.00 | 0-9 |
| 085 Rosas Moreno - Sullivan | 12 / 14 | 0.00 | 0.27 | 9-14 |
| 048 Independencia - Azueta | 2 / 11 | 0.26 | 0.00 | 1-6 |
| 026 Reforma - Versalles | 4 / 14 | 0.19 | 0.00 | 1-8 |
| 003 Reforma - Insurgentes | 4 / 28 | 0.14 | 0.00 | 1-7 |
| 260 Av. Juárez-Balderas | 13 / 20 | 0.00 | 0.13 | 9-19 |
| 012 Río Lerma - Villalongín | 9 / 13 | 0.00 | 0.06 | 6-12 |
| 086 Sullivan-Insurgentes | 5 / 17 | 0.06 | 0.00 | 2-8 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 098 (20/31) a 041 (0/31)
2. Llevar **5 bicis** de 260 (13/20) a 112 (0/23)
3. Llevar **5 bicis** de 085 (12/14) a 114 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2804 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

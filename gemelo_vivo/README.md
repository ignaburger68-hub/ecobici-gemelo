# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 13:19 (hora de Ciudad de México).

## Último pronóstico: 26/12 13:19 a 14:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 0 / 24 | 0.98 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.00 | 0.98 | 8-13 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.98 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.73 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 11 / 12 | 0.00 | 0.53 | 7-12 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.39 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 4 / 14 | 0.30 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 4 / 10 | 0.25 | 0.01 | 0-6 |
| 029 Reforma - Bucareli | 4 / 32 | 0.15 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 012 (13/13) a 041 (0/31)
2. Llevar **6 bicis** de 085 (11/12) a 115 (0/24)
3. Llevar **8 bicis** de 116 (17/23) a 118 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2811 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

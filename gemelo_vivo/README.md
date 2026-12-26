# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 13:34 (hora de Ciudad de México).

## Último pronóstico: 26/12 13:34 a 14:34

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 24 | 0.99 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-2 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.73 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.72 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 12 / 13 | 0.00 | 0.55 | 8-13 |
| 114 Lucerna-Abraham González | 3 / 23 | 0.22 | 0.00 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 4 / 29 | 0.21 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 5 / 10 | 0.17 | 0.05 | 1-8 |
| 085 Rosas Moreno - Sullivan | 10 / 13 | 0.00 | 0.17 | 6-12 |
| 026 Reforma - Versalles | 6 / 13 | 0.08 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 012 (12/13) a 118 (0/19)
2. Llevar **11 bicis** de 555 (24/32) a 115 (0/24)
3. Llevar **11 bicis** de 098 (18/30) a 041 (2/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2812 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

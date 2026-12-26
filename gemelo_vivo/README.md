# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 12:22 (hora de Ciudad de México).

## Último pronóstico: 26/12 12:22 a 13:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.98 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 1 / 24 | 0.72 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.49 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.39 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 4 / 14 | 0.31 | 0.00 | 0-7 |
| 020 Reforma- Río Támesis | 6 / 22 | 0.18 | 0.00 | 1-9 |
| 012 Río Lerma - Villalongín | 10 / 13 | 0.00 | 0.15 | 7-12 |
| 003 Reforma - Insurgentes | 5 / 29 | 0.13 | 0.00 | 1-8 |
| 048 Independencia - Azueta | 4 / 11 | 0.11 | 0.02 | 1-7 |
| 113 General Prim-Versalles | 4 / 15 | 0.10 | 0.00 | 1-6 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 555 (25/32) a 041 (0/31)
2. Llevar **5 bicis** de 012 (10/13) a 115 (1/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2807 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

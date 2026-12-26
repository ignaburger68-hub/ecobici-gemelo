# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 12:07 (hora de Ciudad de México).

## Último pronóstico: 26/12 12:07 a 13:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 24 | 0.98 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.98 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 0 / 11 | 0.98 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.67 | 0.00 | 0-3 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.49 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 5 / 22 | 0.27 | 0.00 | 0-8 |
| 026 Reforma - Versalles | 4 / 14 | 0.27 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 3 / 15 | 0.19 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 10 / 13 | 0.00 | 0.15 | 7-12 |
| 260 Av. Juárez-Balderas | 14 / 20 | 0.00 | 0.14 | 9-19 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 555 (22/32) a 041 (0/31)
2. Llevar **6 bicis** de 260 (14/20) a 115 (0/24)
3. Llevar **5 bicis** de 012 (10/13) a 048 (0/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2806 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

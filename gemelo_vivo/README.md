# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 10:56 (hora de Ciudad de México).

## Último pronóstico: 26/12 10:55 a 11:55

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 0 / 11 | 0.97 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.60 | 0.00 | 1-12 |
| 260 Av. Juárez-Balderas | 15 / 20 | 0.00 | 0.44 | 12-20 |
| 026 Reforma - Versalles | 3 / 14 | 0.42 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 10 / 13 | 0.00 | 0.18 | 7-12 |
| 003 Reforma - Insurgentes | 4 / 28 | 0.14 | 0.00 | 1-8 |
| 020 Reforma- Río Támesis | 8 / 22 | 0.06 | 0.00 | 3-14 |
| 115 Roma-Dinamarca | 6 / 23 | 0.05 | 0.00 | 2-9 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 260 (15/20) a 112 (0/23)
2. Llevar **11 bicis** de 555 (24/33) a 041 (2/31)
3. Llevar **5 bicis** de 012 (10/13) a 114 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2801 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

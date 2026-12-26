# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 10:27 (hora de Ciudad de México).

## Último pronóstico: 26/12 10:27 a 11:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 22 | 0.98 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.98 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 0 / 11 | 0.97 | 0.01 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.73 | 0.00 | 1-14 |
| 012 Río Lerma - Villalongín | 10 / 13 | 0.00 | 0.36 | 7-13 |
| 026 Reforma - Versalles | 6 / 14 | 0.07 | 0.04 | 2-12 |
| 020 Reforma- Río Támesis | 6 / 22 | 0.07 | 0.00 | 3-14 |
| 260 Av. Juárez-Balderas | 7 / 19 | 0.04 | 0.05 | 5-16 |
| 119 Turín-Abraham González | 7 / 29 | 0.04 | 0.00 | 3-10 |
| 086 Sullivan-Insurgentes | 9 / 17 | 0.00 | 0.03 | 6-14 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 012 (10/13) a 112 (0/22)
2. Llevar **10 bicis** de 098 (21/31) a 041 (1/32)
3. Llevar **6 bicis** de 010 (14/25) a 114 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2799 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

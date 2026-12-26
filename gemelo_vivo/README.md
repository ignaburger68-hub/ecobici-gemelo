# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 09:44 (hora de Ciudad de México).

## Último pronóstico: 26/12 09:43 a 10:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 23 / 23 | 0.00 | 0.99 | 19-23 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.60 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.56 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.54 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.42 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 2 / 32 | 0.42 | 0.00 | 2-14 |
| 012 Río Lerma - Villalongín | 11 / 15 | 0.00 | 0.20 | 9-15 |
| 020 Reforma- Río Támesis | 4 / 22 | 0.17 | 0.00 | 2-12 |
| 260 Av. Juárez-Balderas | 3 / 20 | 0.16 | 0.00 | 2-11 |
| 115 Roma-Dinamarca | 19 / 25 | 0.00 | 0.10 | 16-24 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 116 (23/23) a 041 (2/32)
2. Llevar **5 bicis** de 012 (11/15) a 086 (1/17)
3. Llevar **8 bicis** de 115 (19/25) a 256 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2796 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

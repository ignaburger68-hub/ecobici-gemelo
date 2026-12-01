# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 07:50 (hora de Ciudad de México).

## Último pronóstico: 01/12 07:50 a 08:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.99 | 0.00 | 0-2 |
| 114 Lucerna-Abraham González | 0 / 22 | 0.98 | 0.00 | 1-11 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.93 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 3 / 20 | 0.91 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 32 / 32 | 0.00 | 0.91 | 18-30 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.89 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 14 / 17 | 0.00 | 0.89 | 13-17 |
| 555 Ribera de San Cosme - Insurg | 2 / 30 | 0.86 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 6 / 29 | 0.70 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 3 / 27 | 0.55 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 118 (14/17) a 256 (0/21)
2. Llevar **15 bicis** de 270 (32/32) a 555 (2/30)
3. Llevar **6 bicis** de 113 (6/15) a 260 (3/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1016 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.036 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.237 | 0.059 |
| Persistencia 0/1 | 0.237 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

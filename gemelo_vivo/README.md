# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 08:04 (hora de Ciudad de México).

## Último pronóstico: 01/12 08:04 a 09:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 1.00 | 14-17 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 1.00 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 0 / 30 | 0.99 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 1 / 20 | 0.93 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 0 / 22 | 0.91 | 0.01 | 2-15 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.90 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.84 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 5 / 28 | 0.80 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 23 / 27 | 0.00 | 0.71 | 22-27 |
| 085 Rosas Moreno - Sullivan | 4 / 13 | 0.68 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 118 (17/17) a 256 (0/21)
2. Llevar **15 bicis** de 010 (23/27) a 555 (0/30)
3. Llevar **13 bicis** de 117 (14/27) a 041 (1/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1017 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.036 |
| Sin resincronizar | 0.234 | 0.082 |
| Persistencia | 0.237 | 0.059 |
| Persistencia 0/1 | 0.237 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

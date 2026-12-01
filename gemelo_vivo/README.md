# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 08:18 (hora de Ciudad de México).

## Último pronóstico: 01/12 08:18 a 09:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 1.00 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 0 / 31 | 1.00 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 32 | 0.99 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.98 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 0 / 19 | 0.97 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.94 | 14-18 |
| 117 Londres-Nápoles | 20 / 30 | 0.00 | 0.85 | 28-30 |
| 010 Reforma - Ramírez | 20 / 27 | 0.00 | 0.78 | 22-27 |
| 259 Tómas Alva Edison-Ponciano A | 10 / 26 | 0.75 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 117 (20/30) a 555 (0/31)
2. Llevar **13 bicis** de 010 (20/27) a 086 (0/16)
3. Llevar **13 bicis** de 118 (17/18) a 263 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1018 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

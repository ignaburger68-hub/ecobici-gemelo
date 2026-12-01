# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 07:21 (hora de Ciudad de México).

## Último pronóstico: 01/12 07:21 a 08:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 16 | 1.00 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 0 / 22 | 0.99 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 0.91 | 15-26 |
| 260 Av. Juárez-Balderas | 8 / 20 | 0.65 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 6 / 22 | 0.64 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 8 / 31 | 0.57 | 0.00 | 0-8 |
| 270 De la República-Ponciano Arr | 31 / 32 | 0.00 | 0.53 | 20-30 |
| 118 Liverpool-Dinamarca | 9 / 17 | 0.00 | 0.50 | 10-17 |
| 116 Londres-Roma | 2 / 20 | 0.49 | 0.01 | 2-13 |
| 112 Av. Morelos-Abraham González | 5 / 20 | 0.31 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 270 (31/32) a 086 (0/16)
2. Llevar **8 bicis** de 118 (9/17) a 555 (8/31)
3. Llevar **11 bicis** de 450 (30/30) a 256 (6/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1014 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 06:52 (hora de Ciudad de México).

## Último pronóstico: 01/12 06:52 a 07:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 22 | 1.00 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 32 / 32 | 0.00 | 0.99 | 25-31 |
| 116 Londres-Roma | 0 / 20 | 0.98 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 5 / 16 | 0.78 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 1 / 28 | 0.63 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 6 / 21 | 0.53 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 1 / 25 | 0.49 | 0.00 | 1-8 |
| 555 Ribera de San Cosme - Insurg | 13 / 32 | 0.43 | 0.00 | 0-10 |
| 031 Hamburgo - Insurgentes | 4 / 31 | 0.36 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 2 / 15 | 0.29 | 0.00 | 1-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 270 (32/32) a 086 (5/16)
2. Llevar **12 bicis** de 450 (28/30) a 114 (0/22)
3. Llevar **15 bicis** de 107-108 (49/57) a 555 (13/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1012 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.036 |
| Sin resincronizar | 0.236 | 0.083 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

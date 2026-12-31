# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 13:57 (hora de Ciudad de México).

## Último pronóstico: 31/12 13:57 a 14:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.01 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 26 | 0.95 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 1 / 22 | 0.93 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 2 / 24 | 0.87 | 0.00 | 0-4 |
| 116 Londres-Roma | 1 / 22 | 0.83 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 2 / 13 | 0.74 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 3 / 16 | 0.65 | 0.01 | 0-8 |
| 085 Rosas Moreno - Sullivan | 2 / 11 | 0.63 | 0.02 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 26 | 0.52 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 3 / 22 | 0.51 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 031 (28/35) a 041 (1/26)
2. Llevar **11 bicis** de 119 (17/27) a 010 (2/24)
3. Llevar **7 bicis** de 260 (12/16) a 115 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3170 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.089 |
| Persistencia 0/1 | 0.162 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

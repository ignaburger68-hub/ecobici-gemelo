# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 06:13 (hora de Ciudad de México).

## Último pronóstico: 15/12 06:13 a 07:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 12 | 0.99 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 7 / 7 | 0.01 | 0.99 | 3-7 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.98 | 26-30 |
| 260 Av. Juárez-Balderas | 17 / 17 | 0.00 | 0.96 | 9-17 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.78 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 31 / 32 | 0.00 | 0.72 | 29-32 |
| 113 General Prim-Versalles | 1 / 14 | 0.65 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 19 / 25 | 0.00 | 0.61 | 20-25 |
| 256 Gómez Farías-Sadi Carnot | 20 / 21 | 0.00 | 0.56 | 14-21 |
| 085 Rosas Moreno - Sullivan | 11 / 13 | 0.00 | 0.50 | 9-13 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 010 (19/25) a 086 (0/12)
2. Llevar **9 bicis** de 270 (31/32) a 114 (1/23)
3. Llevar **8 bicis** de 256 (20/21) a 113 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2001 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.200 | 0.101 |
| Persistencia | 0.199 | 0.090 |
| Persistencia 0/1 | 0.199 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

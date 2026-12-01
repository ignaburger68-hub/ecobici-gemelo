# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 07:06 (hora de Ciudad de México).

## Último pronóstico: 01/12 07:06 a 08:06

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

Sin datos de clima para esta hora: se toma como normal.

El clima multiplica los **retiros por 1.00** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 32 / 32 | 0.00 | 0.98 | 23-31 |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 0.96 | 18-27 |
| 086 Sullivan-Insurgentes | 3 / 16 | 0.93 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 1 / 22 | 0.87 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 7 / 31 | 0.58 | 0.00 | 0-8 |
| 085 Rosas Moreno - Sullivan | 12 / 14 | 0.01 | 0.54 | 6-14 |
| 260 Av. Juárez-Balderas | 9 / 20 | 0.53 | 0.00 | 0-6 |
| 116 Londres-Roma | 2 / 20 | 0.47 | 0.00 | 1-9 |
| 118 Liverpool-Dinamarca | 7 / 17 | 0.00 | 0.41 | 8-17 |
| 112 Av. Morelos-Abraham González | 4 / 20 | 0.36 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 270 (32/32) a 086 (3/16)
2. Llevar **7 bicis** de 118 (7/17) a 555 (7/31)
3. Llevar **5 bicis** de 085 (12/14) a 114 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1013 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.036 |
| Sin resincronizar | 0.235 | 0.083 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 13:37 (hora de Ciudad de México).

## Último pronóstico: 15/12 13:37 a 14:37

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 1.00 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 1.00 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-2 |
| 260 Av. Juárez-Balderas | 0 / 20 | 0.99 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.99 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 27 | 0.99 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 0 / 21 | 0.98 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 0 / 32 | 0.97 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 9 / 9 | 0.23 | 0.95 | 0-8 |
| 010 Reforma - Ramírez | 1 / 24 | 0.92 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 098 (28/29) a 041 (0/27)
2. Llevar **10 bicis** de 116 (18/21) a 010 (1/24)
3. Llevar **6 bicis** de 113 (11/12) a 270 (0/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2029 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.199 | 0.101 |
| Persistencia | 0.198 | 0.091 |
| Persistencia 0/1 | 0.198 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

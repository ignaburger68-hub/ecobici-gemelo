# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 13:52 (hora de Ciudad de México).

## Último pronóstico: 15/12 13:52 a 14:52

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
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 0.99 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 0 / 31 | 0.99 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 0 / 19 | 0.99 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.99 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 9 / 9 | 0.36 | 0.94 | 0-7 |
| 270 De la República-Ponciano Arr | 1 / 32 | 0.93 | 0.00 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 29 / 29 | 0.00 | 0.93 | 18-28 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.88 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 2 / 24 | 0.88 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.87 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 098 (29/29) a 041 (0/27)
2. Llevar **9 bicis** de 116 (17/21) a 003 (0/31)
3. Llevar **8 bicis** de 118 (13/18) a 010 (2/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2030 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.199 | 0.101 |
| Persistencia | 0.199 | 0.091 |
| Persistencia 0/1 | 0.199 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

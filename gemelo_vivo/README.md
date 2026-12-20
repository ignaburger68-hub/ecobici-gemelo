# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 14:15 (hora de Ciudad de México).

## Último pronóstico: 20/12 14:15 a 15:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.7 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.98 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 30 / 31 | 0.00 | 0.85 | 27-31 |
| 260 Av. Juárez-Balderas | 17 / 18 | 0.00 | 0.84 | 11-18 |
| 008 Reforma - General Prim | 1 / 15 | 0.82 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 1 / 27 | 0.74 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.73 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.72 | 12-17 |
| 086 Sullivan-Insurgentes | 1 / 13 | 0.70 | 0.03 | 0-8 |
| 048 Independencia - Azueta | 8 / 10 | 0.04 | 0.63 | 3-10 |
| 010 Reforma - Ramírez | 3 / 25 | 0.54 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 117 (30/31) a 256 (0/23)
2. Llevar **8 bicis** de 260 (17/18) a 008 (1/15)
3. Llevar **14 bicis** de 031 (33/36) a 555 (4/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2389 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

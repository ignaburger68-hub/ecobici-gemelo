# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 12:27 (hora de Ciudad de México).

## Último pronóstico: 28/12 12:27 a 13:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 25 | 0.99 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 1 / 16 | 0.77 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.77 | 6-10 |
| 041 Reforma - Av. de la Repúblic | 2 / 26 | 0.73 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.71 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 2 / 28 | 0.51 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.46 | 21-29 |
| 003 Reforma - Insurgentes | 3 / 28 | 0.32 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 048 (9/10) a 086 (0/16)
2. Llevar **10 bicis** de 098 (29/30) a 256 (0/22)
3. Llevar **8 bicis** de 118 (16/19) a 041 (2/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2950 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.169 | 0.091 |
| Persistencia 0/1 | 0.169 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 13:52 (hora de Ciudad de México).

## Último pronóstico: 28/12 13:52 a 14:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.5 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 0 / 28 | 0.98 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 1 / 26 | 0.95 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.83 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.82 | 15-20 |
| 008 Reforma - General Prim | 1 / 16 | 0.77 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.72 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.61 | 0.00 | 0-3 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.55 | 21-28 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.54 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 3 / 27 | 0.44 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 260 (19/20) a 041 (1/26)
2. Llevar **13 bicis** de 098 (27/28) a 270 (0/28)
3. Llevar **7 bicis** de 118 (15/19) a 086 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2956 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.169 | 0.090 |
| Persistencia 0/1 | 0.169 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

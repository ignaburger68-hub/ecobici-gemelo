# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 16:56 (hora de Ciudad de México).

## Último pronóstico: 03/12 16:56 a 17:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.8 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 107-108 Tolsa-Balderas | 5 / 5 | 0.22 | 1.00 | 2-5 |
| 086 Sullivan-Insurgentes | 14 / 16 | 0.00 | 0.95 | 10-16 |
| 008 Reforma - General Prim | 12 / 13 | 0.01 | 0.95 | 7-13 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.94 | 25-28 |
| 260 Av. Juárez-Balderas | 14 / 19 | 0.00 | 0.91 | 16-19 |
| 555 Ribera de San Cosme - Insurg | 26 / 29 | 0.00 | 0.85 | 25-29 |
| 118 Liverpool-Dinamarca | 15 / 17 | 0.00 | 0.83 | 10-17 |
| 119 Turín-Abraham González | 22 / 23 | 0.00 | 0.78 | 14-23 |
| 029 Reforma - Bucareli | 27 / 30 | 0.00 | 0.75 | 24-30 |
| 048 Independencia - Azueta | 5 / 9 | 0.04 | 0.72 | 5-9 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 086 (14/16) a 010 (5/21)
2. Llevar **18 bicis** de 555 (26/29) a 255 (2/32)
3. Llevar **13 bicis** de 260 (14/19) a 263 (2/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1196 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.105 | 0.042 |
| Sin resincronizar | 0.227 | 0.089 |
| Persistencia | 0.231 | 0.072 |
| Persistencia 0/1 | 0.231 | 0.072 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

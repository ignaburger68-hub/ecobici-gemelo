# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 15:33 (hora de Ciudad de México).

## Último pronóstico: 17/12 15:33 a 16:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.2 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 031 Hamburgo - Insurgentes | 33 / 33 | 0.00 | 0.99 | 26-33 |
| 029 Reforma - Bucareli | 29 / 32 | 0.00 | 0.90 | 27-32 |
| 114 Lucerna-Abraham González | 20 / 21 | 0.00 | 0.88 | 17-21 |
| 116 Londres-Roma | 22 / 23 | 0.00 | 0.82 | 16-23 |
| 008 Reforma - General Prim | 1 / 16 | 0.81 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.81 | 0.01 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 1 / 27 | 0.74 | 0.00 | 0-8 |
| 270 De la República-Ponciano Arr | 1 / 30 | 0.68 | 0.00 | 0-7 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.67 | 23-31 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.66 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 031 (33/33) a 008 (1/16)
2. Llevar **15 bicis** de 029 (29/32) a 010 (4/27)
3. Llevar **11 bicis** de 114 (20/21) a 041 (1/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2180 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.197 | 0.104 |
| Persistencia | 0.194 | 0.095 |
| Persistencia 0/1 | 0.194 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

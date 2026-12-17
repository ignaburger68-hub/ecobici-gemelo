# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 15:04 (hora de Ciudad de México).

## Último pronóstico: 17/12 15:04 a 16:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.6 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 16 | 1.00 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 0.98 | 27-31 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.94 | 8-14 |
| 031 Hamburgo - Insurgentes | 33 / 34 | 0.00 | 0.88 | 28-34 |
| 270 De la República-Ponciano Arr | 2 / 30 | 0.81 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 3 / 27 | 0.75 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 20 / 21 | 0.00 | 0.74 | 16-21 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.66 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 4 / 15 | 0.56 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 4 / 12 | 0.49 | 0.01 | 0-7 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (31/31) a 008 (0/16)
2. Llevar **18 bicis** de 031 (33/34) a 270 (2/30)
3. Llevar **8 bicis** de 113 (14/14) a 010 (3/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2178 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

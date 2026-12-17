# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 16:32 (hora de Ciudad de México).

## Último pronóstico: 17/12 16:32 a 17:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 13 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 9 / 9 | 0.02 | 0.99 | 4-9 |
| 114 Lucerna-Abraham González | 19 / 20 | 0.00 | 0.86 | 14-20 |
| 116 Londres-Roma | 22 / 23 | 0.00 | 0.83 | 17-23 |
| 119 Turín-Abraham González | 26 / 27 | 0.00 | 0.73 | 20-27 |
| 008 Reforma - General Prim | 1 / 16 | 0.71 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 8 / 16 | 0.00 | 0.71 | 10-16 |
| 010 Reforma - Ramírez | 3 / 27 | 0.66 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 28 / 32 | 0.00 | 0.63 | 26-32 |
| 118 Liverpool-Dinamarca | 2 / 16 | 0.62 | 0.01 | 1-9 |
| 020 Reforma- Río Támesis | 4 / 18 | 0.48 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 114 (19/20) a 010 (3/27)
2. Llevar **7 bicis** de 086 (8/16) a 008 (1/16)
3. Llevar **5 bicis** de 048 (9/9) a 118 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2184 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

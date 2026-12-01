# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 16:39 (hora de Ciudad de México).

## Último pronóstico: 01/12 16:39 a 17:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 1.00 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.98 | 11-16 |
| 555 Ribera de San Cosme - Insurg | 2 / 30 | 0.93 | 0.00 | 1-12 |
| 270 De la República-Ponciano Arr | 1 / 29 | 0.91 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 1 / 14 | 0.81 | 0.02 | 0-7 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.71 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 7 / 9 | 0.05 | 0.69 | 4-9 |
| 255 José Rosas Moreno-Guillermo  | 3 / 32 | 0.63 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 3 / 19 | 0.62 | 0.00 | 0-9 |
| 008 Reforma - General Prim | 2 / 13 | 0.58 | 0.04 | 0-8 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 086 (16/16) a 010 (0/25)
2. Llevar **11 bicis** de 029 (19/30) a 555 (2/30)
3. Llevar **5 bicis** de 048 (7/9) a 270 (1/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1053 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.236 | 0.081 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 06:46 (hora de Ciudad de México).

## Último pronóstico: 18/12 06:46 a 07:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.9 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 1 / 18 | 0.58 | 0.00 | 0-8 |
| 008 Reforma - General Prim | 1 / 17 | 0.53 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 1 / 25 | 0.52 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 13 / 18 | 0.00 | 0.47 | 14-18 |
| 010 Reforma - Ramírez | 4 / 27 | 0.46 | 0.00 | 0-7 |
| 116 Londres-Roma | 2 / 22 | 0.43 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 7 / 17 | 0.23 | 0.00 | 0-9 |
| 119 Turín-Abraham González | 26 / 28 | 0.00 | 0.17 | 20-27 |
| 012 Río Lerma - Villalongín | 9 / 13 | 0.02 | 0.15 | 4-11 |
| 041 Reforma - Av. de la Repúblic | 8 / 30 | 0.14 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 118 (13/18) a 010 (4/27)
2. Llevar **8 bicis** de 270 (27/31) a 116 (2/22)
3. Llevar **5 bicis** de 119 (26/28) a 020 (1/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2215 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.094 | 0.050 |
| Sin resincronizar | 0.194 | 0.106 |
| Persistencia | 0.192 | 0.097 |
| Persistencia 0/1 | 0.192 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

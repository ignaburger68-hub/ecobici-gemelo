# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 07:00 (hora de Ciudad de México).

## Último pronóstico: 18/12 07:00 a 08:00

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
| 115 Roma-Dinamarca | 0 / 25 | 0.98 | 0.00 | 1-7 |
| 020 Reforma- Río Támesis | 0 / 18 | 0.97 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 4 / 15 | 0.71 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 6 / 27 | 0.60 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 1 / 17 | 0.58 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 12 / 18 | 0.00 | 0.51 | 13-18 |
| 048 Independencia - Azueta | 2 / 8 | 0.49 | 0.02 | 0-5 |
| 116 Londres-Roma | 3 / 22 | 0.36 | 0.00 | 1-7 |
| 041 Reforma - Av. de la Repúblic | 10 / 30 | 0.20 | 0.00 | 0-10 |
| 085 Rosas Moreno - Sullivan | 12 / 15 | 0.02 | 0.19 | 5-13 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 118 (12/18) a 086 (4/15)
2. Llevar **12 bicis** de 270 (27/31) a 010 (6/27)
3. Llevar **5 bicis** de 113 (7/14) a 115 (0/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2216 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

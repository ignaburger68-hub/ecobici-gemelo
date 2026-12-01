# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 17:07 (hora de Ciudad de México).

## Último pronóstico: 01/12 17:07 a 18:07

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
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.99 | 10-16 |
| 010 Reforma - Ramírez | 2 / 25 | 0.94 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 13 / 13 | 0.03 | 0.94 | 5-13 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.89 | 0.00 | 1-13 |
| 048 Independencia - Azueta | 7 / 9 | 0.01 | 0.85 | 5-9 |
| 012 Río Lerma - Villalongín | 3 / 13 | 0.79 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 5 / 16 | 0.02 | 0.67 | 10-16 |
| 117 Londres-Nápoles | 9 / 27 | 0.65 | 0.00 | 0-8 |
| 118 Liverpool-Dinamarca | 2 / 14 | 0.59 | 0.02 | 0-9 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.58 | 0.04 | 3-15 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 086 (16/16) a 010 (2/25)
2. Llevar **6 bicis** de 048 (7/9) a 041 (1/31)
3. Llevar **7 bicis** de 008 (13/13) a 117 (9/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1055 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.235 | 0.081 |
| Persistencia | 0.237 | 0.059 |
| Persistencia 0/1 | 0.237 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

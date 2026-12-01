# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/12/2026 17:22 (hora de Ciudad de México).

## Último pronóstico: 01/12 17:22 a 18:22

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
| 117 Londres-Nápoles | 2 / 27 | 1.00 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.01 | 0.99 | 6-15 |
| 010 Reforma - Ramírez | 0 / 24 | 0.99 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 8 / 9 | 0.00 | 0.96 | 6-9 |
| 270 De la República-Ponciano Arr | 0 / 29 | 0.95 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.95 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.75 | 0.00 | 1-12 |
| 085 Rosas Moreno - Sullivan | 3 / 13 | 0.72 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 12 / 13 | 0.03 | 0.69 | 4-12 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 22 | 0.66 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 086 (16/16) a 117 (2/27)
2. Llevar **7 bicis** de 048 (8/9) a 012 (1/12)
3. Llevar **9 bicis** de 029 (14/30) a 010 (0/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1056 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

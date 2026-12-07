# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 16:59 (hora de Ciudad de México).

## Último pronóstico: 07/12 16:59 a 17:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 15 / 16 | 0.00 | 0.92 | 9-16 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.84 | 0.00 | 1-9 |
| 115 Roma-Dinamarca | 5 / 23 | 0.81 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.78 | 0.00 | 0-8 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.76 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 22 / 23 | 0.00 | 0.76 | 15-23 |
| 086 Sullivan-Insurgentes | 12 / 16 | 0.01 | 0.73 | 8-16 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.72 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 2 / 19 | 0.71 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 6 / 9 | 0.04 | 0.65 | 4-9 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 008 (15/16) a 115 (5/23)
2. Llevar **9 bicis** de 086 (12/16) a 041 (2/30)
3. Llevar **8 bicis** de 116 (19/22) a 085 (2/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1484 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.217 | 0.094 |
| Persistencia | 0.218 | 0.079 |
| Persistencia 0/1 | 0.218 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

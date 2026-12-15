# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 07:26 (hora de Ciudad de México).

## Último pronóstico: 15/12 07:26 a 08:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 14 / 14 | 0.01 | 0.98 | 5-14 |
| 118 Liverpool-Dinamarca | 12 / 18 | 0.00 | 0.86 | 16-18 |
| 270 De la República-Ponciano Arr | 31 / 32 | 0.00 | 0.80 | 22-30 |
| 086 Sullivan-Insurgentes | 2 / 12 | 0.77 | 0.03 | 0-8 |
| 008 Reforma - General Prim | 12 / 14 | 0.00 | 0.71 | 11-14 |
| 020 Reforma- Río Támesis | 12 / 18 | 0.00 | 0.55 | 10-18 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.50 | 0.00 | 1-7 |
| 048 Independencia - Azueta | 7 / 9 | 0.12 | 0.48 | 1-8 |
| 085 Rosas Moreno - Sullivan | 11 / 14 | 0.02 | 0.41 | 4-13 |
| 010 Reforma - Ramírez | 7 / 23 | 0.33 | 0.00 | 1-12 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 118 (12/18) a 086 (2/12)
2. Llevar **6 bicis** de 012 (14/14) a 010 (7/23)
3. Llevar **11 bicis** de 270 (31/32) a 555 (14/34)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2003 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.199 | 0.101 |
| Persistencia | 0.199 | 0.091 |
| Persistencia 0/1 | 0.199 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

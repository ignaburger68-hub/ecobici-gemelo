# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 06:28 (hora de Ciudad de México).

## Último pronóstico: 22/12 06:28 a 07:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.7 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 3 / 14 | 0.55 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.52 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 2 / 22 | 0.51 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 1 / 17 | 0.48 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 1 / 29 | 0.40 | 0.00 | 1-7 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.38 | 0.00 | 1-7 |
| 085 Rosas Moreno - Sullivan | 12 / 15 | 0.00 | 0.34 | 10-15 |
| 048 Independencia - Azueta | 9 / 11 | 0.00 | 0.18 | 6-11 |
| 112 Av. Morelos-Abraham González | 2 / 21 | 0.18 | 0.00 | 1-6 |
| 003 Reforma - Insurgentes | 26 / 29 | 0.00 | 0.15 | 24-28 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 085 (12/15) a 086 (3/14)
2. Llevar **7 bicis** de 270 (24/29) a 114 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2500 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.189 | 0.108 |
| Persistencia | 0.186 | 0.096 |
| Persistencia 0/1 | 0.186 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

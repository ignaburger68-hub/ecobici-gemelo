# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 06:42 (hora de Ciudad de México).

## Último pronóstico: 22/12 06:42 a 07:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 1 / 22 | 0.79 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 3 / 15 | 0.62 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 1 / 17 | 0.53 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.50 | 0.00 | 1-9 |
| 048 Independencia - Azueta | 9 / 11 | 0.00 | 0.38 | 6-11 |
| 003 Reforma - Insurgentes | 25 / 28 | 0.00 | 0.22 | 22-28 |
| 085 Rosas Moreno - Sullivan | 11 / 15 | 0.00 | 0.20 | 7-14 |
| 112 Av. Morelos-Abraham González | 2 / 21 | 0.19 | 0.00 | 1-7 |
| 117 Londres-Nápoles | 2 / 29 | 0.18 | 0.00 | 1-9 |
| 010 Reforma - Ramírez | 3 / 26 | 0.15 | 0.00 | 1-11 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 003 (25/28) a 086 (3/15)
2. Llevar **9 bicis** de 270 (24/29) a 114 (1/22)
3. Llevar **3 bicis** de 048 (9/11) a 008 (1/17)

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

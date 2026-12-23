# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 09:24 (hora de Ciudad de México).

## Último pronóstico: 23/12 09:24 a 10:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.99 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.97 | 27-30 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.74 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 9 / 11 | 0.00 | 0.72 | 7-11 |
| 263 Sadi Carnot - Gómez Farias | 1 / 28 | 0.69 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 2 / 32 | 0.60 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.58 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 12 / 15 | 0.00 | 0.52 | 10-15 |
| 085 Rosas Moreno - Sullivan | 12 / 15 | 0.00 | 0.52 | 11-15 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 26 | 0.47 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 117 (29/30) a 086 (0/17)
2. Llevar **6 bicis** de 048 (9/11) a 256 (1/21)
3. Llevar **7 bicis** de 085 (12/15) a 270 (2/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2582 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.186 | 0.107 |
| Persistencia | 0.182 | 0.095 |
| Persistencia 0/1 | 0.182 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

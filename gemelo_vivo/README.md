# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 06:01 (hora de Ciudad de México).

## Último pronóstico: 07/12 06:01 a 07:01

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.8 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 3 | 0.99 | 0.25 | 0-3 |
| 115 Roma-Dinamarca | 0 / 24 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.60 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.53 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 1 / 27 | 0.33 | 0.00 | 1-6 |
| 114 Lucerna-Abraham González | 3 / 23 | 0.29 | 0.00 | 0-3 |
| 031 Hamburgo - Insurgentes | 2 / 33 | 0.19 | 0.00 | 1-6 |
| 112 Av. Morelos-Abraham González | 2 / 20 | 0.16 | 0.00 | 1-6 |
| 116 Londres-Roma | 3 / 23 | 0.07 | 0.00 | 2-7 |
| 260 Av. Juárez-Balderas | 18 / 21 | 0.00 | 0.06 | 12-19 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 260 (18/21) a 086 (2/16)
2. Llevar **9 bicis** de 450 (17/28) a 041 (1/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1441 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

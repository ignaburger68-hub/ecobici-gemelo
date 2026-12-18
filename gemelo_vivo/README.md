# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 16:18 (hora de Ciudad de México).

## Último pronóstico: 18/12 16:18 a 17:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.98 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 0 / 22 | 0.97 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 12 / 16 | 0.00 | 0.93 | 13-16 |
| 115 Roma-Dinamarca | 2 / 23 | 0.81 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 1 / 18 | 0.79 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.77 | 0.01 | 0-7 |
| 031 Hamburgo - Insurgentes | 31 / 32 | 0.00 | 0.73 | 21-31 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.72 | 0.00 | 0-7 |
| 117 Londres-Nápoles | 27 / 29 | 0.00 | 0.51 | 18-28 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.47 | 0.01 | 1-9 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 086 (12/16) a 010 (0/22)
2. Llevar **11 bicis** de 031 (31/32) a 115 (2/23)
3. Llevar **12 bicis** de 117 (27/29) a 041 (2/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2255 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.192 | 0.107 |
| Persistencia | 0.189 | 0.096 |
| Persistencia 0/1 | 0.189 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

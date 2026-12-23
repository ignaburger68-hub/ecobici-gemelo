# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 14:40 (hora de Ciudad de México).

## Último pronóstico: 23/12 14:40 a 15:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.9 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 1 / 16 | 0.91 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 26 / 27 | 0.00 | 0.84 | 23-27 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.73 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 7 / 25 | 0.60 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 3 / 21 | 0.58 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 9 / 11 | 0.01 | 0.55 | 4-11 |
| 003 Reforma - Insurgentes | 3 / 28 | 0.47 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 3 / 15 | 0.45 | 0.00 | 0-7 |
| 263 Sadi Carnot - Gómez Farias | 2 / 29 | 0.40 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 11 / 17 | 0.00 | 0.39 | 9-17 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 117 (26/27) a 008 (1/16)
2. Llevar **8 bicis** de 086 (11/17) a 115 (7/25)
3. Llevar **5 bicis** de 048 (9/11) a 041 (2/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2604 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.049 |
| Sin resincronizar | 0.185 | 0.107 |
| Persistencia | 0.181 | 0.095 |
| Persistencia 0/1 | 0.181 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

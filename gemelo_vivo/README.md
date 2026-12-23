# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 16:48 (hora de Ciudad de México).

## Último pronóstico: 23/12 16:48 a 17:48

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.8 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 031 Hamburgo - Insurgentes | 32 / 32 | 0.00 | 0.99 | 24-32 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.99 | 19-20 |
| 117 Londres-Nápoles | 28 / 28 | 0.00 | 0.97 | 20-28 |
| 048 Independencia - Azueta | 0 / 10 | 0.97 | 0.07 | 1-9 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.96 | 0.00 | 1-9 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.79 | 0.00 | 1-9 |
| 008 Reforma - General Prim | 1 / 16 | 0.64 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.58 | 0.00 | 0-8 |
| 020 Reforma- Río Támesis | 18 / 21 | 0.00 | 0.51 | 15-21 |
| 086 Sullivan-Insurgentes | 6 / 17 | 0.01 | 0.47 | 7-17 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 260 (19/20) a 041 (1/30)
2. Llevar **15 bicis** de 031 (32/32) a 263 (0/29)
3. Llevar **5 bicis** de 117 (28/28) a 048 (0/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2613 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.185 | 0.107 |
| Persistencia | 0.181 | 0.095 |
| Persistencia 0/1 | 0.181 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

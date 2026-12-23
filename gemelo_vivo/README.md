# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 14:26 (hora de Ciudad de México).

## Último pronóstico: 23/12 14:25 a 15:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**24.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.97 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 26 / 27 | 0.00 | 0.91 | 23-27 |
| 048 Independencia - Azueta | 9 / 11 | 0.00 | 0.72 | 6-11 |
| 012 Río Lerma - Villalongín | 3 / 15 | 0.42 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 4 / 17 | 0.37 | 0.00 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 26 | 0.35 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 15 / 19 | 0.00 | 0.34 | 10-19 |
| 260 Av. Juárez-Balderas | 13 / 20 | 0.00 | 0.34 | 12-20 |
| 263 Sadi Carnot - Gómez Farias | 2 / 29 | 0.33 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 10 / 17 | 0.00 | 0.29 | 8-17 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 117 (26/27) a 041 (0/30)
2. Llevar **5 bicis** de 048 (9/11) a 012 (3/15)
3. Llevar **7 bicis** de 260 (13/20) a 008 (4/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2603 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

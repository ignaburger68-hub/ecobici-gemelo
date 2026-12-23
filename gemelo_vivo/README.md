# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 14:11 (hora de Ciudad de México).

## Último pronóstico: 23/12 14:11 a 15:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**24.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.99 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 27 / 28 | 0.00 | 0.93 | 24-28 |
| 048 Independencia - Azueta | 9 / 11 | 0.00 | 0.70 | 7-11 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.66 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.59 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 16 / 20 | 0.00 | 0.56 | 15-20 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.44 | 8-15 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.36 | 0.00 | 0-7 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 26 | 0.27 | 0.00 | 1-8 |
| 114 Lucerna-Abraham González | 19 / 22 | 0.00 | 0.24 | 13-21 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 117 (27/28) a 041 (0/30)
2. Llevar **5 bicis** de 048 (9/11) a 012 (2/15)
3. Llevar **9 bicis** de 260 (16/20) a 263 (1/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2602 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.049 |
| Sin resincronizar | 0.186 | 0.107 |
| Persistencia | 0.181 | 0.095 |
| Persistencia 0/1 | 0.181 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

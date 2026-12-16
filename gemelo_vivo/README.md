# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 14:35 (hora de Ciudad de México).

## Último pronóstico: 16/12 14:35 a 15:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**24.0 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 31 / 31 | 0.00 | 0.98 | 27-31 |
| 116 Londres-Roma | 22 / 22 | 0.00 | 0.98 | 17-22 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.98 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 0 / 13 | 0.98 | 0.01 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.92 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 13 / 14 | 0.01 | 0.80 | 6-14 |
| 026 Reforma - Versalles | 1 / 15 | 0.72 | 0.01 | 0-8 |
| 098 Emilio Dondé-Av. Balderas | 29 / 31 | 0.00 | 0.57 | 24-31 |
| 555 Ribera de San Cosme - Insurg | 25 / 33 | 0.00 | 0.44 | 23-33 |
| 118 Liverpool-Dinamarca | 15 / 19 | 0.00 | 0.41 | 10-19 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 117 (31/31) a 256 (1/23)
2. Llevar **8 bicis** de 116 (22/22) a 012 (0/13)
3. Llevar **5 bicis** de 113 (13/14) a 026 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2104 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.197 | 0.093 |
| Persistencia 0/1 | 0.197 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

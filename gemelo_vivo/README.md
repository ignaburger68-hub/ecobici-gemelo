# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 17:27 (hora de Ciudad de México).

## Último pronóstico: 27/12 17:27 a 18:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.1 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.85** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.99 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 10 / 10 | 0.01 | 0.98 | 5-10 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.98 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.96 | 15-21 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.96 | 25-33 |
| 116 Londres-Roma | 22 / 23 | 0.00 | 0.83 | 16-23 |
| 008 Reforma - General Prim | 1 / 15 | 0.81 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 23 / 24 | 0.00 | 0.70 | 16-24 |
| 012 Río Lerma - Villalongín | 2 / 13 | 0.56 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 3 / 31 | 0.42 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 029 (33/33) a 256 (0/21)
2. Llevar **9 bicis** de 116 (22/23) a 008 (1/15)
3. Llevar **9 bicis** de 260 (21/21) a 263 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2899 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

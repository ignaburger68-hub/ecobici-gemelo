# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 14:45 (hora de Ciudad de México).

## Último pronóstico: 30/11 14:45 a 15:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.3 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 0 / 30 | 0.99 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 32 | 0.99 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 1 / 13 | 0.93 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 1 / 11 | 0.89 | 0.01 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.83 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 13 / 14 | 0.06 | 0.75 | 3-13 |
| 012 Río Lerma - Villalongín | 3 / 15 | 0.66 | 0.00 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 2 / 31 | 0.66 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.61 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 5 / 25 | 0.60 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 114 (21/23) a 041 (0/32)
2. Llevar **20 bicis** de 107-108 (42/57) a 117 (0/30)
3. Llevar **6 bicis** de 113 (13/14) a 026 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

974 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.058 |
| Persistencia 0/1 | 0.238 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

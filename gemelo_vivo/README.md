# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 08:42 (hora de Ciudad de México).

## Último pronóstico: 19/12 08:42 a 09:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.99 | 15-17 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.98 | 6-10 |
| 098 Emilio Dondé-Av. Balderas | 27 / 27 | 0.00 | 0.98 | 24-27 |
| 270 De la República-Ponciano Arr | 30 / 31 | 0.00 | 0.79 | 25-31 |
| 107-108 Tolsa-Balderas | 1 / 59 | 0.79 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 2 / 15 | 0.34 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 24 / 28 | 0.00 | 0.27 | 19-27 |
| 010 Reforma - Ramírez | 3 / 22 | 0.26 | 0.00 | 1-9 |
| 012 Río Lerma - Villalongín | 11 / 15 | 0.00 | 0.14 | 7-14 |
| 116 Londres-Roma | 4 / 21 | 0.13 | 0.00 | 2-10 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 118 (17/17) a 107-108 (1/59)
2. Llevar **8 bicis** de 270 (30/31) a 008 (2/15)
3. Llevar **5 bicis** de 048 (10/10) a 010 (3/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2295 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

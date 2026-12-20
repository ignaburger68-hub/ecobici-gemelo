# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 16:08 (hora de Ciudad de México).

## Último pronóstico: 20/12 16:08 a 17:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 30-33 |
| 098 Emilio Dondé-Av. Balderas | 31 / 31 | 0.00 | 0.98 | 26-31 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.97 | 12-17 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.96 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 27 / 29 | 0.00 | 0.84 | 24-29 |
| 117 Londres-Nápoles | 30 / 31 | 0.00 | 0.78 | 26-31 |
| 048 Independencia - Azueta | 9 / 10 | 0.01 | 0.75 | 5-10 |
| 260 Av. Juárez-Balderas | 16 / 19 | 0.00 | 0.58 | 13-19 |
| 010 Reforma - Ramírez | 2 / 25 | 0.46 | 0.00 | 1-8 |
| 012 Río Lerma - Villalongín | 3 / 13 | 0.40 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 029 (33/33) a 256 (0/22)
2. Llevar **14 bicis** de 270 (27/29) a 010 (2/25)
3. Llevar **6 bicis** de 098 (31/31) a 012 (3/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2397 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 13:57 (hora de Ciudad de México).

## Último pronóstico: 24/12 13:57 a 14:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.1 °C** · sin lluvia · viento 13 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 11 | 0.98 | 0.02 | 0-6 |
| 010 Reforma - Ramírez | 0 / 25 | 0.95 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.76 | 7-11 |
| 555 Ribera de San Cosme - Insurg | 31 / 34 | 0.00 | 0.69 | 29-34 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.48 | 9-15 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.47 | 0.00 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 27 | 0.00 | 0.46 | 22-27 |
| 450 Ramos Arizpe- Av México Teno | 25 / 30 | 0.00 | 0.39 | 24-30 |
| 270 De la República-Ponciano Arr | 26 / 31 | 0.00 | 0.36 | 23-31 |
| 041 Reforma - Av. de la Repúblic | 4 / 30 | 0.34 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 555 (31/34) a 010 (0/25)
2. Llevar **5 bicis** de 048 (10/11) a 085 (0/11)
3. Llevar **12 bicis** de 450 (25/30) a 041 (4/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2672 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.049 |
| Sin resincronizar | 0.183 | 0.108 |
| Persistencia | 0.177 | 0.095 |
| Persistencia 0/1 | 0.177 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

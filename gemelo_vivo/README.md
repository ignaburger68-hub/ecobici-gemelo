# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 20:57 (hora de Ciudad de México).

## Último pronóstico: 14/12 20:57 a 21:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.0 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 26 / 26 | 0.00 | 1.00 | 22-26 |
| 098 Emilio Dondé-Av. Balderas | 29 / 29 | 0.00 | 1.00 | 28-29 |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 1.00 | 28-30 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 1.00 | 29-33 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 25 | 0.00 | 1.00 | 23-25 |
| 086 Sullivan-Insurgentes | 13 / 13 | 0.00 | 0.99 | 9-13 |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.00 | 0.99 | 10-13 |
| 263 Sadi Carnot - Gómez Farias | 27 / 27 | 0.00 | 0.99 | 25-27 |
| 010 Reforma - Ramírez | 23 / 23 | 0.00 | 0.98 | 16-23 |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 0.98 | 17-19 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 555 (33/33) a 115 (2/22)
2. Llevar **14 bicis** de 260 (18/19) a 114 (1/23)
3. Llevar **17 bicis** de 029 (26/26) a 117 (4/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1989 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.201 | 0.098 |
| Persistencia | 0.200 | 0.090 |
| Persistencia 0/1 | 0.200 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

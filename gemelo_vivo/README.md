# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 11:37 (hora de Ciudad de México).

## Último pronóstico: 14/12 11:37 a 12:37

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.99 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.99 | 20-23 |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.99 | 0.00 | 0-2 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.98 | 27-30 |
| 010 Reforma - Ramírez | 0 / 23 | 0.98 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 11 / 11 | 0.00 | 0.98 | 7-11 |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.01 | 0.96 | 5-12 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.85 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 26 | 0.85 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.84 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 114 (23/23) a 010 (0/23)
2. Llevar **15 bicis** de 098 (30/30) a 041 (1/28)
3. Llevar **12 bicis** de 116 (21/22) a 270 (1/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1950 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 17:54 (hora de Ciudad de México).

## Último pronóstico: 29/11 17:53 a 18:53

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.3 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 0 / 10 | 0.99 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 24 | 0.99 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.98 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 27 | 0.78 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.72 | 0.00 | 0-2 |
| 112 Av. Morelos-Abraham González | 3 / 20 | 0.71 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 4 / 30 | 0.58 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 29 / 32 | 0.00 | 0.50 | 24-32 |
| 255 José Rosas Moreno-Guillermo  | 2 / 33 | 0.44 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 3 / 28 | 0.43 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (29/32) a 041 (2/27)
2. Llevar **15 bicis** de 107-108 (56/59) a 031 (4/30)
3. Llevar **11 bicis** de 259 (19/23) a 112 (3/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

916 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

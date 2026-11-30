# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 18:08 (hora de Ciudad de México).

## Último pronóstico: 29/11 18:08 a 19:08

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
| 112 Av. Morelos-Abraham González | 1 / 20 | 0.98 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.93 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 5 / 30 | 0.83 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 2 / 19 | 0.79 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.76 | 25-33 |
| 010 Reforma - Ramírez | 1 / 24 | 0.74 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 1 / 11 | 0.61 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 3 / 18 | 0.59 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 3 / 28 | 0.56 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 3 / 17 | 0.49 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (32/33) a 112 (1/20)
2. Llevar **19 bicis** de 107-108 (55/59) a 031 (5/30)
3. Llevar **17 bicis** de 107-108 (55/59) a 041 (1/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

917 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

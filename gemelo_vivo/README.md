# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 18:22 (hora de Ciudad de México).

## Último pronóstico: 29/11 18:22 a 19:22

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
| 112 Av. Morelos-Abraham González | 0 / 20 | 0.99 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 16 | 0.70 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 2 / 27 | 0.69 | 0.00 | 0-8 |
| 010 Reforma - Ramírez | 1 / 24 | 0.66 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 30 / 33 | 0.00 | 0.66 | 26-33 |
| 107-108 Tolsa-Balderas | 58 / 59 | 0.00 | 0.59 | 53-59 |
| 115 Roma-Dinamarca | 2 / 19 | 0.53 | 0.00 | 0-9 |
| 048 Independencia - Azueta | 7 / 10 | 0.04 | 0.35 | 3-10 |
| 012 Río Lerma - Villalongín | 2 / 11 | 0.28 | 0.01 | 0-6 |
| 026 Reforma - Versalles | 4 / 13 | 0.28 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 029 (30/33) a 112 (0/20)
2. Llevar **11 bicis** de 107-108 (58/59) a 041 (2/27)
3. Llevar **7 bicis** de 259 (19/23) a 008 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

918 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 18:36 (hora de Ciudad de México).

## Último pronóstico: 29/11 18:36 a 19:36

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.2 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 20 | 0.99 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 0 / 9 | 0.98 | 0.01 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.85 | 0.00 | 1-11 |
| 115 Roma-Dinamarca | 1 / 19 | 0.73 | 0.00 | 0-9 |
| 029 Reforma - Bucareli | 29 / 32 | 0.00 | 0.58 | 24-32 |
| 010 Reforma - Ramírez | 2 / 24 | 0.52 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 2 / 16 | 0.52 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 8 / 10 | 0.02 | 0.51 | 4-10 |
| 113 General Prim-Versalles | 12 / 14 | 0.00 | 0.44 | 9-14 |
| 031 Hamburgo - Insurgentes | 5 / 30 | 0.37 | 0.00 | 2-12 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (29/32) a 112 (0/20)
2. Llevar **7 bicis** de 113 (12/14) a 041 (1/28)
3. Llevar **4 bicis** de 048 (8/10) a 115 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

919 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

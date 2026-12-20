# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 18:15 (hora de Ciudad de México).

## Último pronóstico: 19/12 18:15 a 19:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.2 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.97** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 0.98 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 1 / 24 | 0.76 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 4 / 23 | 0.76 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 3 / 14 | 0.62 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 16 / 18 | 0.00 | 0.60 | 12-18 |
| 012 Río Lerma - Villalongín | 12 / 14 | 0.00 | 0.55 | 9-14 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.54 | 8-15 |
| 031 Hamburgo - Insurgentes | 8 / 36 | 0.51 | 0.00 | 0-9 |
| 255 José Rosas Moreno-Guillermo  | 2 / 34 | 0.49 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 118 (16/18) a 041 (0/27)
2. Llevar **7 bicis** de 012 (12/14) a 008 (0/16)
3. Llevar **12 bicis** de 119 (25/29) a 112 (4/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2335 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

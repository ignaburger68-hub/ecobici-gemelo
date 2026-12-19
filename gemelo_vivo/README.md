# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 17:47 (hora de Ciudad de México).

## Último pronóstico: 19/12 17:46 a 18:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.2 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 255 José Rosas Moreno-Guillermo  | 0 / 34 | 0.98 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.98 | 9-15 |
| 048 Independencia - Azueta | 1 / 11 | 0.83 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.79 | 0.00 | 0-6 |
| 116 Londres-Roma | 21 / 22 | 0.00 | 0.77 | 13-21 |
| 010 Reforma - Ramírez | 1 / 24 | 0.77 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 28 / 29 | 0.00 | 0.76 | 23-29 |
| 114 Lucerna-Abraham González | 19 / 20 | 0.00 | 0.71 | 11-19 |
| 012 Río Lerma - Villalongín | 14 / 15 | 0.00 | 0.67 | 11-15 |
| 118 Liverpool-Dinamarca | 16 / 18 | 0.00 | 0.56 | 14-18 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 119 (28/29) a 041 (2/29)
2. Llevar **7 bicis** de 113 (15/15) a 255 (0/34)
3. Llevar **5 bicis** de 116 (21/22) a 048 (1/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2333 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

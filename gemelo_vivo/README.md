# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 18:29 (hora de Ciudad de México).

## Último pronóstico: 19/12 18:29 a 19:29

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
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.99 | 14-18 |
| 041 Reforma - Av. de la Repúblic | 0 / 28 | 0.98 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 1 / 15 | 0.87 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 17 | 0.82 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 4 / 23 | 0.77 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 24 | 0.74 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 6 / 35 | 0.66 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 3 / 9 | 0.54 | 0.03 | 0-6 |
| 116 Londres-Roma | 21 / 22 | 0.00 | 0.52 | 10-20 |
| 255 José Rosas Moreno-Guillermo  | 2 / 35 | 0.49 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 118 (18/18) a 041 (0/28)
2. Llevar **15 bicis** de 119 (27/29) a 031 (6/35)
3. Llevar **8 bicis** de 116 (21/22) a 026 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2336 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

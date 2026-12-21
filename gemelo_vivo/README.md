# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 21:08 (hora de Ciudad de México).

## Último pronóstico: 20/12 21:08 a 22:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.2 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 25 | 0.99 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 12 / 12 | 0.00 | 0.99 | 9-12 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.99 | 15-17 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 30-33 |
| 041 Reforma - Av. de la Repúblic | 27 / 29 | 0.00 | 0.79 | 23-29 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.57 | 27-31 |
| 008 Reforma - General Prim | 2 / 11 | 0.51 | 0.03 | 0-8 |
| 048 Independencia - Azueta | 8 / 10 | 0.00 | 0.48 | 6-10 |
| 026 Reforma - Versalles | 12 / 15 | 0.00 | 0.41 | 9-15 |
| 114 Lucerna-Abraham González | 17 / 19 | 0.00 | 0.39 | 16-19 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 029 (33/33) a 263 (0/25)
2. Llevar **14 bicis** de 041 (27/29) a 256 (2/21)
3. Llevar **8 bicis** de 086 (12/12) a 115 (4/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2418 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

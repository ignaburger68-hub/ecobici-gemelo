# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 21:36 (hora de Ciudad de México).

## Último pronóstico: 19/12 21:36 a 22:36

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 003 Reforma - Insurgentes | 0 / 31 | 0.94 | 0.00 | 0-8 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.76 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 2 / 10 | 0.41 | 0.03 | 0-7 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.36 | 14-19 |
| 010 Reforma - Ramírez | 3 / 27 | 0.31 | 0.00 | 0-9 |
| 086 Sullivan-Insurgentes | 3 / 16 | 0.25 | 0.01 | 1-10 |
| 115 Roma-Dinamarca | 4 / 24 | 0.23 | 0.00 | 1-9 |
| 008 Reforma - General Prim | 11 / 17 | 0.01 | 0.17 | 6-16 |
| 119 Turín-Abraham González | 25 / 29 | 0.00 | 0.15 | 22-28 |
| 113 General Prim-Versalles | 3 / 14 | 0.13 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 118 (17/19) a 003 (0/31)
2. Llevar **11 bicis** de 119 (25/29) a 256 (1/23)
3. Llevar **4 bicis** de 008 (11/17) a 010 (3/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2349 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 22:19 (hora de Ciudad de México).

## Último pronóstico: 20/12 22:19 a 23:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.0 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 26 / 26 | 0.00 | 0.99 | 24-26 |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 0.99 | 30-32 |
| 086 Sullivan-Insurgentes | 11 / 12 | 0.00 | 0.76 | 9-12 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.61 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.52 | 14-17 |
| 041 Reforma - Av. de la Repúblic | 26 / 29 | 0.00 | 0.20 | 23-28 |
| 008 Reforma - General Prim | 3 / 12 | 0.16 | 0.00 | 1-5 |
| 113 General Prim-Versalles | 2 / 11 | 0.15 | 0.00 | 1-5 |
| 115 Roma-Dinamarca | 3 / 24 | 0.13 | 0.00 | 1-5 |
| 263 Sadi Carnot - Gómez Farias | 2 / 25 | 0.10 | 0.00 | 1-5 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 029 (32/32) a 256 (1/22)
2. Llevar **9 bicis** de 450 (26/26) a 115 (3/24)
3. Llevar **5 bicis** de 086 (11/12) a 008 (3/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2423 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

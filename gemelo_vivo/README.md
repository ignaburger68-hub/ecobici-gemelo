# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 01:52 (hora de Ciudad de México).

## Último pronóstico: 20/12 22:49 a 23:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.6 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 0.98 | 30-32 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.98 | 15-17 |
| 450 Ramos Arizpe- Av México Teno | 25 / 26 | 0.00 | 0.66 | 23-26 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.58 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 10 / 12 | 0.00 | 0.39 | 8-12 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.33 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 28 / 31 | 0.00 | 0.26 | 27-31 |
| 041 Reforma - Av. de la Repúblic | 27 / 29 | 0.00 | 0.22 | 23-29 |
| 263 Sadi Carnot - Gómez Farias | 2 / 25 | 0.12 | 0.00 | 1-4 |
| 115 Roma-Dinamarca | 3 / 24 | 0.09 | 0.00 | 1-5 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 029 (32/32) a 256 (1/22)
2. Llevar **6 bicis** de 118 (17/17) a 085 (1/14)
3. Llevar **7 bicis** de 450 (25/26) a 263 (2/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2429 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

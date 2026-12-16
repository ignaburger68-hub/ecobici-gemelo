# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 16:58 (hora de Ciudad de México).

## Último pronóstico: 16/12 16:57 a 17:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 1.00 | 11-16 |
| 010 Reforma - Ramírez | 0 / 26 | 0.99 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 1 / 23 | 0.97 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.97 | 0.00 | 1-10 |
| 116 Londres-Roma | 22 / 22 | 0.00 | 0.94 | 16-22 |
| 031 Hamburgo - Insurgentes | 37 / 37 | 0.00 | 0.90 | 22-36 |
| 041 Reforma - Av. de la Repúblic | 3 / 30 | 0.70 | 0.00 | 0-9 |
| 118 Liverpool-Dinamarca | 15 / 18 | 0.00 | 0.66 | 11-18 |
| 008 Reforma - General Prim | 3 / 17 | 0.65 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 26 / 32 | 0.00 | 0.63 | 25-32 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 086 (16/16) a 115 (1/23)
2. Llevar **18 bicis** de 029 (26/32) a 010 (0/26)
3. Llevar **11 bicis** de 116 (22/22) a 041 (3/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2114 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.197 | 0.093 |
| Persistencia 0/1 | 0.197 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 27/12/2026 17:56 (hora de Ciudad de México).

## Último pronóstico: 27/12 17:56 a 18:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.0 °C** · sin lluvia · viento 11 km/h · día fin de semana

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.87** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | 10-15 km/h | 1.000 | 1.000 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.89 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 2 / 16 | 0.64 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 9 / 10 | 0.04 | 0.61 | 3-10 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.57 | 25-33 |
| 031 Hamburgo - Insurgentes | 6 / 34 | 0.52 | 0.00 | 0-7 |
| 263 Sadi Carnot - Gómez Farias | 2 / 29 | 0.50 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 3 / 11 | 0.46 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 4 / 20 | 0.41 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 5 / 24 | 0.24 | 0.00 | 1-9 |
| 041 Reforma - Av. de la Repúblic | 21 / 24 | 0.00 | 0.22 | 12-22 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (31/33) a 256 (1/21)
2. Llevar **9 bicis** de 041 (21/24) a 031 (6/34)
3. Llevar **4 bicis** de 048 (9/10) a 008 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2901 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

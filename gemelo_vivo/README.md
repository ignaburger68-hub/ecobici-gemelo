# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 15:36 (hora de Ciudad de México).

## Último pronóstico: 18/12 15:36 a 16:36

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 28 / 29 | 0.00 | 0.89 | 21-29 |
| 029 Reforma - Bucareli | 26 / 31 | 0.00 | 0.83 | 25-31 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.80 | 0.00 | 0-7 |
| 020 Reforma- Río Támesis | 1 / 18 | 0.75 | 0.00 | 0-7 |
| 118 Liverpool-Dinamarca | 17 / 18 | 0.00 | 0.71 | 9-18 |
| 010 Reforma - Ramírez | 3 / 22 | 0.67 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.67 | 0.00 | 1-11 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.64 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.61 | 0.01 | 1-9 |
| 026 Reforma - Versalles | 4 / 13 | 0.53 | 0.01 | 0-6 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (26/31) a 010 (3/22)
2. Llevar **7 bicis** de 117 (28/29) a 085 (1/13)
3. Llevar **9 bicis** de 031 (27/33) a 020 (1/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2252 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.192 | 0.107 |
| Persistencia | 0.190 | 0.096 |
| Persistencia 0/1 | 0.190 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

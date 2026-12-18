# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 14:39 (hora de Ciudad de México).

## Último pronóstico: 18/12 14:39 a 15:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.99 | 11-18 |
| 003 Reforma - Insurgentes | 0 / 30 | 0.98 | 0.00 | 0-8 |
| 115 Roma-Dinamarca | 3 / 23 | 0.89 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 27 / 29 | 0.00 | 0.74 | 24-29 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.72 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 3 / 22 | 0.59 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 3 / 13 | 0.54 | 0.01 | 0-6 |
| 026 Reforma - Versalles | 11 / 14 | 0.01 | 0.52 | 6-13 |
| 012 Río Lerma - Villalongín | 3 / 15 | 0.49 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 6 / 22 | 0.40 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 118 (18/18) a 115 (3/23)
2. Llevar **16 bicis** de 117 (27/29) a 003 (0/30)
3. Llevar **6 bicis** de 026 (11/14) a 041 (2/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2248 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.193 | 0.106 |
| Persistencia | 0.190 | 0.096 |
| Persistencia 0/1 | 0.190 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

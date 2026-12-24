# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 12:46 (hora de Ciudad de México).

## Último pronóstico: 24/12 12:46 a 13:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.82** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.98 | 7-11 |
| 113 General Prim-Versalles | 0 / 14 | 0.97 | 0.00 | 1-7 |
| 116 Londres-Roma | 1 / 23 | 0.79 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 32 / 33 | 0.00 | 0.69 | 28-33 |
| 119 Turín-Abraham González | 2 / 29 | 0.66 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 3 / 31 | 0.61 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.55 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 12 / 15 | 0.00 | 0.45 | 10-15 |
| 256 Gómez Farías-Sadi Carnot | 3 / 23 | 0.43 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 3 / 14 | 0.41 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 048 (11/11) a 116 (1/23)
2. Llevar **13 bicis** de 270 (32/33) a 041 (3/31)
3. Llevar **5 bicis** de 012 (12/15) a 113 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2667 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.049 |
| Sin resincronizar | 0.183 | 0.107 |
| Persistencia | 0.177 | 0.095 |
| Persistencia 0/1 | 0.177 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

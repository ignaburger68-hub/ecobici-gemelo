# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 14:00 (hora de Ciudad de México).

## Último pronóstico: 14/12 13:59 a 14:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.1 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 1.00 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.98 | 9-14 |
| 010 Reforma - Ramírez | 0 / 24 | 0.98 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 0 / 10 | 0.97 | 0.08 | 1-8 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.96 | 0.01 | 0-7 |
| 116 Londres-Roma | 22 / 23 | 0.00 | 0.89 | 16-23 |
| 555 Ribera de San Cosme - Insurg | 1 / 35 | 0.86 | 0.00 | 0-9 |
| 270 De la República-Ponciano Arr | 1 / 32 | 0.84 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 12 / 13 | 0.02 | 0.79 | 5-13 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.78 | 0.08 | 2-12 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 116 (22/23) a 010 (0/24)
2. Llevar **9 bicis** de 113 (14/14) a 263 (0/29)
3. Llevar **9 bicis** de 118 (14/17) a 270 (1/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1960 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

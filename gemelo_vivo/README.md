# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 08:14 (hora de Ciudad de México).

## Último pronóstico: 24/12 08:14 a 09:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.2 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 1.00 | 15-17 |
| 026 Reforma - Versalles | 0 / 12 | 0.93 | 0.02 | 2-9 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.74 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 9 / 11 | 0.00 | 0.42 | 6-11 |
| 003 Reforma - Insurgentes | 3 / 30 | 0.36 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 5 / 22 | 0.17 | 0.00 | 1-10 |
| 116 Londres-Roma | 3 / 23 | 0.10 | 0.00 | 2-12 |
| 113 General Prim-Versalles | 4 / 15 | 0.01 | 0.09 | 5-14 |
| 263 Sadi Carnot - Gómez Farias | 9 / 29 | 0.06 | 0.00 | 1-8 |
| 270 De la República-Ponciano Arr | 29 / 33 | 0.00 | 0.05 | 19-30 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 008 (17/17) a 086 (1/17)
2. Llevar **4 bicis** de 048 (9/11) a 003 (3/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2648 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.183 | 0.108 |
| Persistencia | 0.178 | 0.095 |
| Persistencia 0/1 | 0.178 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

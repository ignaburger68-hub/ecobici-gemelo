# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 08:00 (hora de Ciudad de México).

## Último pronóstico: 24/12 08:00 a 09:00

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
| 026 Reforma - Versalles | 0 / 12 | 0.96 | 0.03 | 2-9 |
| 008 Reforma - General Prim | 16 / 17 | 0.00 | 0.85 | 14-17 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.79 | 0.00 | 0-5 |
| 116 Londres-Roma | 2 / 23 | 0.23 | 0.00 | 1-10 |
| 048 Independencia - Azueta | 8 / 11 | 0.00 | 0.21 | 5-11 |
| 010 Reforma - Ramírez | 19 / 27 | 0.00 | 0.20 | 18-27 |
| 020 Reforma- Río Támesis | 5 / 21 | 0.17 | 0.00 | 1-11 |
| 085 Rosas Moreno - Sullivan | 11 / 15 | 0.01 | 0.10 | 6-14 |
| 012 Río Lerma - Villalongín | 11 / 15 | 0.01 | 0.07 | 5-13 |
| 263 Sadi Carnot - Gómez Farias | 9 / 29 | 0.07 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 008 (16/17) a 086 (1/17)
2. Llevar **6 bicis** de 010 (19/27) a 020 (5/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2647 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.183 | 0.108 |
| Persistencia | 0.179 | 0.095 |
| Persistencia 0/1 | 0.179 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

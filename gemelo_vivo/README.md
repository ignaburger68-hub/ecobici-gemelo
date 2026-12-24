# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 08:29 (hora de Ciudad de México).

## Último pronóstico: 24/12 08:29 a 09:29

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
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.98 | 7-11 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.98 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 12 / 15 | 0.00 | 0.57 | 10-15 |
| 020 Reforma- Río Támesis | 5 / 22 | 0.17 | 0.00 | 1-10 |
| 263 Sadi Carnot - Gómez Farias | 8 / 28 | 0.17 | 0.00 | 0-7 |
| 003 Reforma - Insurgentes | 5 / 31 | 0.16 | 0.00 | 1-7 |
| 085 Rosas Moreno - Sullivan | 11 / 15 | 0.00 | 0.13 | 7-14 |
| 256 Gómez Farías-Sadi Carnot | 8 / 23 | 0.12 | 0.00 | 1-9 |
| 116 Londres-Roma | 4 / 23 | 0.08 | 0.00 | 2-11 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 008 (17/17) a 086 (0/17)
2. Llevar **5 bicis** de 048 (11/11) a 020 (5/22)
3. Llevar **7 bicis** de 026 (12/15) a 263 (8/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2649 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

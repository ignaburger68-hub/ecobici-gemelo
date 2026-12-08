# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 17:14 (hora de Ciudad de México).

## Último pronóstico: 08/12 17:14 a 18:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 1 / 23 | 0.99 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 13 / 13 | 0.02 | 0.98 | 6-13 |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.97 | 0.00 | 1-8 |
| 107-108 Tolsa-Balderas | 0 / 57 | 0.94 | 0.00 | 2-15 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 0.92 | 13-23 |
| 008 Reforma - General Prim | 15 / 15 | 0.02 | 0.91 | 4-14 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.82 | 0.00 | 1-10 |
| 116 Londres-Roma | 18 / 20 | 0.00 | 0.79 | 13-20 |
| 085 Rosas Moreno - Sullivan | 4 / 12 | 0.75 | 0.01 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 3 / 30 | 0.75 | 0.00 | 1-11 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 086 (13/13) a 010 (1/23)
2. Llevar **11 bicis** de 116 (18/20) a 031 (6/32)
3. Llevar **8 bicis** de 260 (12/20) a 041 (3/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1557 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.045 |
| Sin resincronizar | 0.214 | 0.095 |
| Persistencia | 0.213 | 0.082 |
| Persistencia 0/1 | 0.213 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

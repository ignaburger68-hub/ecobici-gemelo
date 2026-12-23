# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 11:32 (hora de Ciudad de México).

## Último pronóstico: 23/12 11:32 a 12:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.9 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.99 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 30 / 30 | 0.00 | 0.97 | 25-30 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.97 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.64 | 12-19 |
| 263 Sadi Carnot - Gómez Farias | 1 / 28 | 0.60 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 20 / 22 | 0.00 | 0.57 | 17-22 |
| 020 Reforma- Río Támesis | 2 / 21 | 0.49 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 9 / 11 | 0.03 | 0.47 | 3-10 |
| 259 Tómas Alva Edison-Ponciano A | 3 / 26 | 0.45 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 4 / 31 | 0.41 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 117 (30/30) a 086 (0/17)
2. Llevar **11 bicis** de 114 (20/22) a 256 (0/21)
3. Llevar **7 bicis** de 118 (18/19) a 270 (4/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2591 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.186 | 0.107 |
| Persistencia | 0.182 | 0.095 |
| Persistencia 0/1 | 0.182 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

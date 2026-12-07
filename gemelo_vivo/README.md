# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 14:37 (hora de Ciudad de México).

## Último pronóstico: 07/12 14:37 a 15:37

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.01 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 0 / 30 | 0.99 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 0 / 32 | 0.97 | 0.00 | 0-9 |
| 256 Gómez Farías-Sadi Carnot | 1 / 18 | 0.94 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.85 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 1 / 28 | 0.84 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 3 / 19 | 0.74 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 2 / 31 | 0.67 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 20 / 21 | 0.00 | 0.67 | 11-20 |
| 008 Reforma - General Prim | 16 / 17 | 0.00 | 0.62 | 9-17 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 119 (22/25) a 555 (0/32)
2. Llevar **10 bicis** de 114 (20/21) a 256 (1/18)
3. Llevar **6 bicis** de 008 (16/17) a 048 (0/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1474 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.217 | 0.094 |
| Persistencia | 0.219 | 0.079 |
| Persistencia 0/1 | 0.219 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 07:11 (hora de Ciudad de México).

## Último pronóstico: 02/12 07:11 a 08:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**6.0 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 29 / 29 | 0.00 | 1.00 | 25-29 |
| 256 Gómez Farías-Sadi Carnot | 17 / 17 | 0.01 | 0.95 | 5-16 |
| 086 Sullivan-Insurgentes | 3 / 14 | 0.88 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.86 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 8 / 16 | 0.00 | 0.74 | 11-16 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.62 | 0.00 | 1-9 |
| 260 Av. Juárez-Balderas | 7 / 16 | 0.60 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 18 / 22 | 0.00 | 0.57 | 14-22 |
| 259 Tómas Alva Edison-Ponciano A | 22 / 24 | 0.00 | 0.56 | 17-24 |
| 012 Río Lerma - Villalongín | 3 / 10 | 0.41 | 0.09 | 0-7 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 029 (29/29) a 086 (3/14)
2. Llevar **7 bicis** de 118 (8/16) a 260 (7/16)
3. Llevar **9 bicis** de 010 (18/22) a 114 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1084 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.108 | 0.036 |
| Sin resincronizar | 0.235 | 0.082 |
| Persistencia | 0.239 | 0.061 |
| Persistencia 0/1 | 0.239 | 0.061 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

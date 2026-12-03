# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 07:52 (hora de Ciudad de México).

## Último pronóstico: 03/12 07:52 a 08:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 21 / 22 | 0.00 | 1.00 | 18-22 |
| 114 Lucerna-Abraham González | 0 / 21 | 0.97 | 0.00 | 2-12 |
| 263 Sadi Carnot - Gómez Farias | 0 / 4 | 0.97 | 0.20 | 0-4 |
| 020 Reforma- Río Támesis | 17 / 18 | 0.00 | 0.95 | 10-18 |
| 555 Ribera de San Cosme - Insurg | 3 / 26 | 0.92 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 2 / 14 | 0.90 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 14 / 18 | 0.00 | 0.85 | 14-18 |
| 086 Sullivan-Insurgentes | 4 / 8 | 0.79 | 0.22 | 0-4 |
| 012 Río Lerma - Villalongín | 8 / 9 | 0.31 | 0.67 | 0-8 |
| 256 Gómez Farías-Sadi Carnot | 8 / 18 | 0.62 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 115 (21/22) a 555 (3/26)
2. Llevar **10 bicis** de 020 (17/18) a 260 (2/14)
3. Llevar **8 bicis** de 118 (14/18) a 256 (8/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1158 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.108 | 0.039 |
| Sin resincronizar | 0.234 | 0.087 |
| Persistencia | 0.237 | 0.067 |
| Persistencia 0/1 | 0.237 | 0.067 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

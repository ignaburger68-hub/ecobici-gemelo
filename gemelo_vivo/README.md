# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 07:39 (hora de Ciudad de México).

## Último pronóstico: 22/12 07:39 a 08:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 14 | 1.00 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 2 / 21 | 0.84 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 2 / 22 | 0.79 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 6 / 22 | 0.65 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 7 / 21 | 0.60 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.42 | 0.00 | 1-7 |
| 012 Río Lerma - Villalongín | 7 / 15 | 0.34 | 0.00 | 0-7 |
| 031 Hamburgo - Insurgentes | 3 / 35 | 0.32 | 0.00 | 2-12 |
| 048 Independencia - Azueta | 9 / 11 | 0.01 | 0.31 | 4-10 |
| 555 Ribera de San Cosme - Insurg | 14 / 31 | 0.27 | 0.00 | 1-14 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 116 (14/22) a 086 (0/14)
2. Llevar **12 bicis** de 098 (25/31) a 020 (2/22)
3. Llevar **12 bicis** de 003 (24/29) a 256 (6/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2503 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.189 | 0.107 |
| Persistencia | 0.186 | 0.096 |
| Persistencia 0/1 | 0.186 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

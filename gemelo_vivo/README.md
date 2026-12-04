# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 07:42 (hora de Ciudad de México).

## Último pronóstico: 04/12 07:42 a 08:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 1 / 27 | 0.98 | 0.00 | 0-1 |
| 107-108 Tolsa-Balderas | 4 / 4 | 0.98 | 0.76 | 0-1 |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.98 | 5-11 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.84 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 4 / 29 | 0.73 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 7 / 20 | 0.70 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 14 | 0.58 | 0.00 | 1-7 |
| 020 Reforma- Río Támesis | 13 / 19 | 0.00 | 0.51 | 11-19 |
| 555 Ribera de San Cosme - Insurg | 11 / 34 | 0.51 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 11 / 13 | 0.05 | 0.43 | 3-12 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 117 (14/26) a 263 (1/27)
2. Llevar **9 bicis** de 020 (13/19) a 256 (7/20)
3. Llevar **6 bicis** de 048 (11/11) a 086 (2/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1229 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.043 |
| Sin resincronizar | 0.222 | 0.092 |
| Persistencia | 0.225 | 0.076 |
| Persistencia 0/1 | 0.225 | 0.076 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

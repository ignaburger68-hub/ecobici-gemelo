# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 07:27 (hora de Ciudad de México).

## Último pronóstico: 04/12 07:27 a 08:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.1 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.97 | 6-11 |
| 263 Sadi Carnot - Gómez Farias | 1 / 27 | 0.97 | 0.00 | 0-1 |
| 107-108 Tolsa-Balderas | 5 / 5 | 0.96 | 0.97 | 0-2 |
| 086 Sullivan-Insurgentes | 3 / 14 | 0.92 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 7 / 20 | 0.64 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 10 / 12 | 0.03 | 0.59 | 5-12 |
| 041 Reforma - Av. de la Repúblic | 6 / 29 | 0.47 | 0.00 | 0-7 |
| 020 Reforma- Río Támesis | 12 / 19 | 0.00 | 0.39 | 10-19 |
| 450 Ramos Arizpe- Av México Teno | 29 / 30 | 0.00 | 0.33 | 13-25 |
| 555 Ribera de San Cosme - Insurg | 15 / 34 | 0.29 | 0.00 | 0-12 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 020 (12/19) a 263 (1/27)
2. Llevar **7 bicis** de 048 (11/11) a 086 (3/14)
3. Llevar **10 bicis** de 270 (23/28) a 256 (7/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1228 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.043 |
| Sin resincronizar | 0.222 | 0.092 |
| Persistencia | 0.225 | 0.077 |
| Persistencia 0/1 | 0.225 | 0.077 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

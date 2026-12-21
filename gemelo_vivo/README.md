# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 07:19 (hora de Ciudad de México).

## Último pronóstico: 21/12 07:19 a 08:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.6 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 25 | 1.00 | 0.00 | 0-1 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 1.00 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.99 | 16-17 |
| 086 Sullivan-Insurgentes | 0 / 12 | 0.99 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.70 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 11 / 12 | 0.02 | 0.68 | 4-11 |
| 555 Ribera de San Cosme - Insurg | 10 / 32 | 0.48 | 0.00 | 0-8 |
| 115 Roma-Dinamarca | 1 / 24 | 0.42 | 0.00 | 2-11 |
| 085 Rosas Moreno - Sullivan | 4 / 14 | 0.38 | 0.00 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 6 / 33 | 0.28 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 118 (16/17) a 256 (0/22)
2. Llevar **19 bicis** de 107-108 (53/58) a 263 (0/25)
3. Llevar **8 bicis** de 098 (26/31) a 086 (0/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2431 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 08:51 (hora de Ciudad de México).

## Último pronóstico: 02/12 08:51 a 09:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 1.00 | 0.00 | 0-1 |
| 270 De la República-Ponciano Arr | 0 / 25 | 1.00 | 0.00 | 0-1 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 23 | 1.00 | 0.00 | 0-1 |
| 555 Ribera de San Cosme - Insurg | 0 / 29 | 1.00 | 0.00 | 0-1 |
| 107-108 Tolsa-Balderas | 1 / 48 | 1.00 | 0.00 | 0-1 |
| 012 Río Lerma - Villalongín | 0 / 10 | 1.00 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 0 / 27 | 1.00 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 0 / 13 | 1.00 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 1 / 18 | 1.00 | 0.00 | 0-2 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 1.00 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 113 (13/14) a 270 (0/25)
2. Llevar **18 bicis** de 029 (25/31) a 555 (0/29)
3. Llevar **12 bicis** de 031 (14/32) a 107-108 (1/48)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1091 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.108 | 0.036 |
| Sin resincronizar | 0.234 | 0.082 |
| Persistencia | 0.239 | 0.060 |
| Persistencia 0/1 | 0.239 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

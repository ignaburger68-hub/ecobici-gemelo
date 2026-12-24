# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 18:00 (hora de Ciudad de México).

## Último pronóstico: 23/12 17:59 a 18:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 1.00 | 30-33 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.99 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 20 / 31 | 0.00 | 0.94 | 29-31 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.92 | 23-26 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.91 | 0.00 | 2-14 |
| 086 Sullivan-Insurgentes | 15 / 17 | 0.00 | 0.87 | 11-17 |
| 270 De la República-Ponciano Arr | 21 / 31 | 0.00 | 0.86 | 29-31 |
| 114 Lucerna-Abraham González | 20 / 21 | 0.00 | 0.66 | 10-20 |
| 255 José Rosas Moreno-Guillermo  | 3 / 35 | 0.58 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 4 / 15 | 0.54 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 555 (20/31) a 118 (0/18)
2. Llevar **15 bicis** de 029 (33/33) a 041 (0/30)
3. Llevar **19 bicis** de 270 (21/31) a 255 (3/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2618 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.049 |
| Sin resincronizar | 0.185 | 0.108 |
| Persistencia | 0.181 | 0.095 |
| Persistencia 0/1 | 0.181 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

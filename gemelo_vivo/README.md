# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 09:07 (hora de Ciudad de México).

## Último pronóstico: 07/12 09:07 a 10:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 0.99 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.99 | 10-14 |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.97 | 13-18 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.96 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 2 / 17 | 0.94 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.93 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 2 / 32 | 0.90 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 1 / 30 | 0.90 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 2 / 34 | 0.79 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.79 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 113 (13/14) a 086 (2/17)
2. Llevar **12 bicis** de 118 (18/18) a 256 (1/19)
3. Llevar **13 bicis** de 117 (18/28) a 270 (2/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1451 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.217 | 0.095 |
| Persistencia | 0.219 | 0.079 |
| Persistencia 0/1 | 0.219 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

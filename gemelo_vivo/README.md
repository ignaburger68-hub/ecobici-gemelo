# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 07:08 (hora de Ciudad de México).

## Último pronóstico: 30/11 07:08 a 08:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**6.0 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 13 / 13 | 0.00 | 1.00 | 10-13 |
| 114 Lucerna-Abraham González | 0 / 22 | 0.99 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 0 / 20 | 0.98 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 1 / 28 | 0.93 | 0.00 | 0-1 |
| 086 Sullivan-Insurgentes | 2 / 14 | 0.91 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 16 | 0.86 | 0.03 | 3-12 |
| 555 Ribera de San Cosme - Insurg | 2 / 28 | 0.84 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 14 / 19 | 0.00 | 0.78 | 13-19 |
| 012 Río Lerma - Villalongín | 2 / 10 | 0.56 | 0.01 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 4 / 27 | 0.41 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 118 (14/19) a 555 (2/28)
2. Llevar **9 bicis** de 026 (13/13) a 086 (2/14)
3. Llevar **12 bicis** de 107-108 (37/58) a 263 (1/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

942 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 07:12 (hora de Ciudad de México).

## Último pronóstico: 07/12 07:12 a 08:12

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 0 / 29 | 1.00 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.96 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 0 / 1 | 0.95 | 0.93 | 1-1 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.85 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 12 / 17 | 0.00 | 0.83 | 12-17 |
| 012 Río Lerma - Villalongín | 13 / 14 | 0.01 | 0.82 | 5-13 |
| 041 Reforma - Av. de la Repúblic | 4 / 27 | 0.78 | 0.00 | 0-3 |
| 116 Londres-Roma | 2 / 23 | 0.45 | 0.00 | 1-9 |
| 270 De la República-Ponciano Arr | 6 / 31 | 0.40 | 0.00 | 0-7 |
| 255 José Rosas Moreno-Guillermo  | 12 / 29 | 0.35 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 118 (12/17) a 555 (0/29)
2. Llevar **9 bicis** de 012 (13/14) a 086 (2/16)
3. Llevar **9 bicis** de 020 (12/20) a 041 (4/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1443 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

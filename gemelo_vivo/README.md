# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 06:58 (hora de Ciudad de México).

## Último pronóstico: 07/12 06:58 a 07:58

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
| 114 Lucerna-Abraham González | 0 / 23 | 1.00 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 1 / 30 | 0.99 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 0 / 2 | 0.94 | 0.75 | 1-2 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.91 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 11 / 17 | 0.00 | 0.80 | 13-17 |
| 031 Hamburgo - Insurgentes | 2 / 33 | 0.42 | 0.00 | 0-8 |
| 115 Roma-Dinamarca | 1 / 24 | 0.39 | 0.00 | 1-8 |
| 012 Río Lerma - Villalongín | 10 / 14 | 0.00 | 0.35 | 7-14 |
| 041 Reforma - Av. de la Repúblic | 4 / 27 | 0.32 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 4 / 15 | 0.20 | 0.01 | 1-8 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 118 (11/17) a 555 (1/30)
2. Llevar **8 bicis** de 012 (10/14) a 086 (1/16)
3. Llevar **6 bicis** de 020 (11/20) a 114 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1442 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 21:03 (hora de Ciudad de México).

## Último pronóstico: 07/12 21:03 a 22:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 7-10 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 0.99 | 29-34 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.98 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.98 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 17 | 0.95 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 2 / 17 | 0.83 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 1 / 29 | 0.75 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 4 / 24 | 0.55 | 0.00 | 0-6 |
| 031 Hamburgo - Insurgentes | 5 / 36 | 0.48 | 0.00 | 0-8 |
| 010 Reforma - Ramírez | 7 / 26 | 0.46 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 555 (34/34) a 086 (2/17)
2. Llevar **7 bicis** de 048 (10/10) a 085 (0/14)
3. Llevar **9 bicis** de 098 (25/29) a 012 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1501 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.216 | 0.094 |
| Persistencia | 0.217 | 0.079 |
| Persistencia 0/1 | 0.217 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

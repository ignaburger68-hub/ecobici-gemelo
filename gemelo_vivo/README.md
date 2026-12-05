# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 19:50 (hora de Ciudad de México).

## Último pronóstico: 04/12 19:50 a 20:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.8 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 17 | 1.00 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 0 / 9 | 0.98 | 0.03 | 0-6 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.83 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.81 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 3 / 26 | 0.80 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 29 / 31 | 0.00 | 0.79 | 22-30 |
| 086 Sullivan-Insurgentes | 1 / 13 | 0.76 | 0.04 | 0-9 |
| 010 Reforma - Ramírez | 2 / 23 | 0.72 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 3 / 14 | 0.62 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 3 / 27 | 0.60 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 031 (29/31) a 020 (0/17)
2. Llevar **13 bicis** de 555 (24/29) a 003 (3/26)
3. Llevar **11 bicis** de 450 (21/29) a 010 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1280 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.219 | 0.095 |
| Persistencia | 0.221 | 0.080 |
| Persistencia 0/1 | 0.221 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

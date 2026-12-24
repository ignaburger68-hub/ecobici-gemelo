# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 16:35 (hora de Ciudad de México).

## Último pronóstico: 24/12 16:35 a 17:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.1 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 0.99 | 11-15 |
| 031 Hamburgo - Insurgentes | 0 / 35 | 0.98 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 1 / 26 | 0.90 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.79 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 1 / 14 | 0.79 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.72 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.71 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 2 / 24 | 0.70 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 1 / 9 | 0.64 | 0.02 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 27 / 30 | 0.00 | 0.60 | 24-30 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 086 (15/15) a 031 (0/35)
2. Llevar **14 bicis** de 450 (27/30) a 010 (1/26)
3. Llevar **11 bicis** de 003 (22/26) a 115 (2/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2683 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.089 | 0.049 |
| Sin resincronizar | 0.183 | 0.108 |
| Persistencia | 0.177 | 0.095 |
| Persistencia 0/1 | 0.177 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

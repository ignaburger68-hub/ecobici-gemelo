# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 07:01 (hora de Ciudad de México).

## Último pronóstico: 12/12 07:01 a 08:01

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.7 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 8-10 |
| 086 Sullivan-Insurgentes | 0 / 14 | 0.98 | 0.00 | 0-4 |
| 107-108 Tolsa-Balderas | 57 / 58 | 0.00 | 0.46 | 53-58 |
| 008 Reforma - General Prim | 14 / 15 | 0.00 | 0.26 | 12-15 |
| 026 Reforma - Versalles | 2 / 13 | 0.09 | 0.00 | 1-5 |
| 098 Emilio Dondé-Av. Balderas | 28 / 30 | 0.00 | 0.09 | 26-29 |
| 119 Turín-Abraham González | 25 / 27 | 0.00 | 0.08 | 21-26 |
| 012 Río Lerma - Villalongín | 11 / 15 | 0.00 | 0.08 | 10-14 |
| 085 Rosas Moreno - Sullivan | 10 / 14 | 0.00 | 0.06 | 8-13 |
| 114 Lucerna-Abraham González | 4 / 23 | 0.04 | 0.00 | 1-5 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 048 (10/10) a 086 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1789 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

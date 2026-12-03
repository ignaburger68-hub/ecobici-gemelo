# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 13:07 (hora de Ciudad de México).

## Último pronóstico: 03/12 13:07 a 14:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.1 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 107-108 Tolsa-Balderas | 2 / 2 | 0.98 | 0.99 | 0-2 |
| 020 Reforma- Río Támesis | 18 / 18 | 0.00 | 0.99 | 14-18 |
| 003 Reforma - Insurgentes | 27 / 27 | 0.00 | 0.98 | 22-27 |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.01 | 0.97 | 5-13 |
| 048 Independencia - Azueta | 0 / 5 | 0.97 | 0.34 | 0-5 |
| 114 Lucerna-Abraham González | 18 / 19 | 0.00 | 0.89 | 15-19 |
| 026 Reforma - Versalles | 11 / 12 | 0.00 | 0.88 | 7-12 |
| 255 José Rosas Moreno-Guillermo  | 1 / 32 | 0.86 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.75 | 0.01 | 0-8 |
| 008 Reforma - General Prim | 13 / 14 | 0.00 | 0.70 | 8-14 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 003 (27/27) a 255 (1/32)
2. Llevar **11 bicis** de 020 (18/18) a 555 (3/30)
3. Llevar **8 bicis** de 114 (18/19) a 086 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1180 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.106 | 0.040 |
| Sin resincronizar | 0.229 | 0.088 |
| Persistencia | 0.234 | 0.070 |
| Persistencia 0/1 | 0.234 | 0.070 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

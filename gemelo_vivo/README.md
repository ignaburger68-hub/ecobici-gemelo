# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 12:38 (hora de Ciudad de México).

## Último pronóstico: 03/12 12:38 a 13:38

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
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.98 | 8-12 |
| 107-108 Tolsa-Balderas | 13 / 13 | 0.01 | 0.97 | 7-13 |
| 048 Independencia - Azueta | 0 / 6 | 0.96 | 0.23 | 0-6 |
| 114 Lucerna-Abraham González | 17 / 18 | 0.00 | 0.92 | 15-18 |
| 256 Gómez Farías-Sadi Carnot | 2 / 21 | 0.88 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 12 / 13 | 0.01 | 0.83 | 7-13 |
| 020 Reforma- Río Támesis | 17 / 18 | 0.00 | 0.75 | 13-18 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.68 | 0.00 | 0-7 |
| 031 Hamburgo - Insurgentes | 25 / 27 | 0.00 | 0.65 | 18-27 |
| 086 Sullivan-Insurgentes | 2 / 17 | 0.63 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 114 (17/18) a 256 (2/21)
2. Llevar **7 bicis** de 107-108 (13/13) a 086 (2/17)
3. Llevar **7 bicis** de 026 (12/12) a 085 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1178 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.106 | 0.040 |
| Sin resincronizar | 0.230 | 0.088 |
| Persistencia | 0.234 | 0.069 |
| Persistencia 0/1 | 0.234 | 0.069 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

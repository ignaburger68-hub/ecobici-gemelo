# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 13:35 (hora de Ciudad de México).

## Último pronóstico: 03/12 13:35 a 14:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 29 / 29 | 0.00 | 0.98 | 23-29 |
| 107-108 Tolsa-Balderas | 5 / 5 | 0.72 | 0.98 | 0-5 |
| 020 Reforma- Río Támesis | 16 / 17 | 0.00 | 0.91 | 12-17 |
| 048 Independencia - Azueta | 1 / 5 | 0.89 | 0.32 | 0-4 |
| 012 Río Lerma - Villalongín | 12 / 13 | 0.01 | 0.81 | 7-13 |
| 555 Ribera de San Cosme - Insurg | 1 / 30 | 0.79 | 0.00 | 1-11 |
| 098 Emilio Dondé-Av. Balderas | 25 / 27 | 0.00 | 0.79 | 21-27 |
| 085 Rosas Moreno - Sullivan | 12 / 14 | 0.00 | 0.75 | 8-14 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.71 | 0.00 | 0-8 |
| 119 Turín-Abraham González | 17 / 22 | 0.00 | 0.70 | 17-22 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 029 (29/29) a 555 (1/30)
2. Llevar **9 bicis** de 020 (16/17) a 256 (1/21)
3. Llevar **12 bicis** de 119 (17/22) a 041 (5/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1182 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.106 | 0.040 |
| Sin resincronizar | 0.229 | 0.088 |
| Persistencia | 0.233 | 0.070 |
| Persistencia 0/1 | 0.233 | 0.070 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

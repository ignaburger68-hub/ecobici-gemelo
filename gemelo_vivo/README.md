# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 13:49 (hora de Ciudad de México).

## Último pronóstico: 03/12 13:49 a 14:49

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
| 048 Independencia - Azueta | 0 / 6 | 1.00 | 0.11 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-7 |
| 098 Emilio Dondé-Av. Balderas | 27 / 27 | 0.00 | 0.96 | 20-27 |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.00 | 0.96 | 7-13 |
| 107-108 Tolsa-Balderas | 5 / 5 | 0.77 | 0.93 | 0-5 |
| 020 Reforma- Río Támesis | 16 / 17 | 0.00 | 0.83 | 11-17 |
| 085 Rosas Moreno - Sullivan | 12 / 13 | 0.01 | 0.82 | 7-13 |
| 029 Reforma - Bucareli | 28 / 29 | 0.00 | 0.82 | 23-29 |
| 555 Ribera de San Cosme - Insurg | 1 / 29 | 0.82 | 0.00 | 1-11 |
| 117 Londres-Nápoles | 25 / 26 | 0.00 | 0.79 | 19-26 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 119 (18/21) a 086 (0/16)
2. Llevar **13 bicis** de 117 (25/26) a 555 (1/29)
3. Llevar **8 bicis** de 012 (13/13) a 256 (3/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1183 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

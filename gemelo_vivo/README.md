# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 12:19 (hora de Ciudad de México).

## Último pronóstico: 21/12 12:19 a 13:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.1 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 1 / 27 | 0.87 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.86 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 1 / 15 | 0.82 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 2 / 19 | 0.80 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 2 / 30 | 0.79 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.78 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 1 / 28 | 0.76 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 3 / 26 | 0.74 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.70 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 098 (29/31) a 555 (2/30)
2. Llevar **12 bicis** de 117 (24/31) a 270 (1/27)
3. Llevar **12 bicis** de 107-108 (21/58) a 010 (3/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2452 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.108 |
| Persistencia | 0.187 | 0.096 |
| Persistencia 0/1 | 0.187 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

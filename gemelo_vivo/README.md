# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 21:03 (hora de Ciudad de México).

## Último pronóstico: 03/12 21:02 a 22:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 0.99 | 29-31 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.99 | 9-11 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 30-33 |
| 116 Londres-Roma | 19 / 19 | 0.00 | 0.99 | 14-19 |
| 041 Reforma - Av. de la Repúblic | 27 / 27 | 0.00 | 0.95 | 22-27 |
| 107-108 Tolsa-Balderas | 5 / 6 | 0.07 | 0.90 | 2-6 |
| 270 De la República-Ponciano Arr | 28 / 30 | 0.00 | 0.83 | 25-30 |
| 010 Reforma - Ramírez | 4 / 23 | 0.80 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.79 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 19 / 20 | 0.00 | 0.78 | 15-20 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (33/33) a 010 (4/23)
2. Llevar **9 bicis** de 450 (31/31) a 086 (2/15)
3. Llevar **12 bicis** de 270 (28/30) a 115 (6/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1213 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.104 | 0.043 |
| Sin resincronizar | 0.224 | 0.091 |
| Persistencia | 0.228 | 0.076 |
| Persistencia 0/1 | 0.228 | 0.076 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

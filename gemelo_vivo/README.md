# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 18:40 (hora de Ciudad de México).

## Último pronóstico: 17/12 18:40 a 19:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.9 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.77** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 1.00 | 13-16 |
| 270 De la República-Ponciano Arr | 27 / 28 | 0.00 | 1.00 | 27-28 |
| 048 Independencia - Azueta | 8 / 8 | 0.00 | 1.00 | 7-8 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 18-19 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 1.00 | 32-33 |
| 029 Reforma - Bucareli | 29 / 33 | 0.00 | 0.99 | 31-33 |
| 450 Ramos Arizpe- Av México Teno | 24 / 29 | 0.00 | 0.96 | 26-29 |
| 116 Londres-Roma | 21 / 23 | 0.00 | 0.83 | 14-23 |
| 012 Río Lerma - Villalongín | 10 / 11 | 0.04 | 0.80 | 3-11 |
| 259 Tómas Alva Edison-Ponciano A | 20 / 25 | 0.00 | 0.69 | 21-25 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (33/33) a 107-108 (18/55)
2. Llevar **20 bicis** de 270 (27/28) a 255 (4/32)
3. Llevar **15 bicis** de 260 (19/19) a 098 (8/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2193 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.094 | 0.050 |
| Sin resincronizar | 0.196 | 0.105 |
| Persistencia | 0.194 | 0.096 |
| Persistencia 0/1 | 0.194 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

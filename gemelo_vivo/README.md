# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 19:06 (hora de Ciudad de México).

## Último pronóstico: 15/12 19:05 a 20:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.9 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 1.00 | 29-31 |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 1.00 | 28-31 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 17-19 |
| 555 Ribera de San Cosme - Insurg | 29 / 29 | 0.00 | 1.00 | 26-29 |
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 041 Reforma - Av. de la Repúblic | 26 / 26 | 0.00 | 1.00 | 23-26 |
| 048 Independencia - Azueta | 8 / 8 | 0.01 | 1.00 | 5-8 |
| 263 Sadi Carnot - Gómez Farias | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 086 Sullivan-Insurgentes | 13 / 15 | 0.00 | 0.98 | 11-15 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.97 | 22-25 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (29/29) a 107-108 (13/57)
2. Llevar **20 bicis** de 029 (31/31) a 003 (3/30)
3. Llevar **16 bicis** de 270 (31/31) a 114 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2052 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.200 | 0.101 |
| Persistencia | 0.199 | 0.091 |
| Persistencia 0/1 | 0.199 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

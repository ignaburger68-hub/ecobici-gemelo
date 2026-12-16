# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 18:23 (hora de Ciudad de México).

## Último pronóstico: 15/12 18:23 a 19:23

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.4 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 1.00 | 29-31 |
| 450 Ramos Arizpe- Av México Teno | 29 / 29 | 0.00 | 1.00 | 26-29 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 16-19 |
| 555 Ribera de San Cosme - Insurg | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 048 Independencia - Azueta | 8 / 8 | 0.01 | 1.00 | 5-8 |
| 098 Emilio Dondé-Av. Balderas | 28 / 28 | 0.00 | 1.00 | 24-28 |
| 115 Roma-Dinamarca | 0 / 22 | 0.99 | 0.00 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 24 | 0.00 | 0.99 | 22-24 |
| 031 Hamburgo - Insurgentes | 0 / 32 | 0.99 | 0.00 | 1-9 |
| 270 De la República-Ponciano Arr | 30 / 32 | 0.00 | 0.97 | 30-32 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (29/29) a 031 (0/32)
2. Llevar **19 bicis** de 029 (31/31) a 115 (0/22)
3. Llevar **20 bicis** de 450 (29/29) a 107-108 (8/56)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2049 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.048 |
| Sin resincronizar | 0.200 | 0.101 |
| Persistencia | 0.199 | 0.091 |
| Persistencia 0/1 | 0.199 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

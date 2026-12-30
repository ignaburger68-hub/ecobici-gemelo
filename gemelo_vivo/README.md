# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 19:27 (hora de Ciudad de México).

## Último pronóstico: 29/12 19:27 a 20:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.3 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 29 / 29 | 0.00 | 0.98 | 24-29 |
| 259 Tómas Alva Edison-Ponciano A | 21 / 22 | 0.00 | 0.92 | 18-22 |
| 048 Independencia - Azueta | 8 / 10 | 0.00 | 0.86 | 6-10 |
| 260 Av. Juárez-Balderas | 17 / 20 | 0.00 | 0.84 | 16-20 |
| 003 Reforma - Insurgentes | 26 / 29 | 0.00 | 0.65 | 23-29 |
| 450 Ramos Arizpe- Av México Teno | 23 / 27 | 0.00 | 0.59 | 16-26 |
| 008 Reforma - General Prim | 2 / 15 | 0.59 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 10 / 15 | 0.00 | 0.56 | 9-15 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.56 | 14-19 |
| 031 Hamburgo - Insurgentes | 30 / 36 | 0.00 | 0.50 | 29-36 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 270 (29/29) a 010 (3/26)
2. Llevar **9 bicis** de 260 (17/20) a 008 (2/15)
3. Llevar **11 bicis** de 259 (21/22) a 119 (5/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3051 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.177 | 0.107 |
| Persistencia | 0.167 | 0.090 |
| Persistencia 0/1 | 0.167 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

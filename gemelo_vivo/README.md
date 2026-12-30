# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 20:10 (hora de Ciudad de México).

## Último pronóstico: 29/12 20:09 a 21:09

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 16-20 |
| 008 Reforma - General Prim | 0 / 16 | 0.98 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.96 | 13-15 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.76 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 3 / 27 | 0.71 | 0.00 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 7 / 33 | 0.62 | 0.00 | 1-10 |
| 031 Hamburgo - Insurgentes | 33 / 36 | 0.00 | 0.47 | 28-36 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.39 | 13-19 |
| 029 Reforma - Bucareli | 28 / 33 | 0.00 | 0.32 | 25-33 |
| 048 Independencia - Azueta | 3 / 10 | 0.29 | 0.03 | 0-7 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 260 (20/20) a 555 (7/33)
2. Llevar **11 bicis** de 086 (14/15) a 010 (3/27)
3. Llevar **11 bicis** de 270 (19/29) a 008 (0/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3054 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.177 | 0.107 |
| Persistencia | 0.166 | 0.090 |
| Persistencia 0/1 | 0.166 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

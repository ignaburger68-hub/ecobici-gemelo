# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 19:55 (hora de Ciudad de México).

## Último pronóstico: 29/12 19:55 a 20:55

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
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.99 | 16-20 |
| 031 Hamburgo - Insurgentes | 35 / 36 | 0.00 | 0.87 | 29-36 |
| 008 Reforma - General Prim | 1 / 15 | 0.73 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 12 / 15 | 0.00 | 0.73 | 11-15 |
| 010 Reforma - Ramírez | 3 / 27 | 0.73 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 5 / 32 | 0.71 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.55 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 26 / 29 | 0.00 | 0.45 | 21-28 |
| 259 Tómas Alva Edison-Ponciano A | 20 / 22 | 0.00 | 0.44 | 16-22 |
| 118 Liverpool-Dinamarca | 16 / 19 | 0.00 | 0.28 | 12-19 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 260 (20/20) a 555 (5/32)
2. Llevar **16 bicis** de 031 (35/36) a 010 (3/27)
3. Llevar **8 bicis** de 086 (12/15) a 008 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3053 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

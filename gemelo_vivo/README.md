# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 17:10 (hora de Ciudad de México).

## Último pronóstico: 03/12 17:10 a 18:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.8 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 107-108 Tolsa-Balderas | 4 / 4 | 0.33 | 1.00 | 1-4 |
| 555 Ribera de San Cosme - Insurg | 29 / 29 | 0.00 | 1.00 | 25-29 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.99 | 11-17 |
| 086 Sullivan-Insurgentes | 15 / 16 | 0.00 | 0.98 | 10-16 |
| 260 Av. Juárez-Balderas | 16 / 19 | 0.00 | 0.97 | 17-19 |
| 029 Reforma - Bucareli | 27 / 30 | 0.00 | 0.93 | 28-30 |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.09 | 0.91 | 2-12 |
| 048 Independencia - Azueta | 7 / 9 | 0.00 | 0.91 | 6-9 |
| 003 Reforma - Insurgentes | 24 / 25 | 0.00 | 0.91 | 19-25 |
| 098 Emilio Dondé-Av. Balderas | 26 / 28 | 0.00 | 0.90 | 25-28 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (29/29) a 255 (1/32)
2. Llevar **14 bicis** de 260 (16/19) a 263 (3/27)
3. Llevar **12 bicis** de 029 (27/30) a 259 (7/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1197 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.105 | 0.042 |
| Sin resincronizar | 0.226 | 0.090 |
| Persistencia | 0.231 | 0.072 |
| Persistencia 0/1 | 0.231 | 0.072 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

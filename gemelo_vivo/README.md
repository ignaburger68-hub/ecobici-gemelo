# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 20:16 (hora de Ciudad de México).

## Último pronóstico: 02/12 20:16 a 21:16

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
| 263 Sadi Carnot - Gómez Farias | 26 / 26 | 0.00 | 1.00 | 25-26 |
| 098 Emilio Dondé-Av. Balderas | 28 / 28 | 0.00 | 1.00 | 26-28 |
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 1.00 | 6-9 |
| 555 Ribera de San Cosme - Insurg | 24 / 24 | 0.00 | 0.99 | 13-23 |
| 270 De la República-Ponciano Arr | 22 / 22 | 0.00 | 0.99 | 18-22 |
| 118 Liverpool-Dinamarca | 0 / 17 | 0.98 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 0 / 27 | 0.97 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 25 / 25 | 0.00 | 0.96 | 18-25 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.93 | 25-28 |
| 256 Gómez Farías-Sadi Carnot | 16 / 17 | 0.00 | 0.93 | 11-17 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 555 (24/24) a 003 (0/27)
2. Llevar **12 bicis** de 263 (26/26) a 115 (1/20)
3. Llevar **14 bicis** de 270 (22/22) a 031 (1/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1139 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.038 |
| Sin resincronizar | 0.237 | 0.085 |
| Persistencia | 0.240 | 0.064 |
| Persistencia 0/1 | 0.240 | 0.064 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

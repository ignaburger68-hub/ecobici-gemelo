# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 21:25 (hora de Ciudad de México).

## Último pronóstico: 14/12 21:25 a 22:25

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.0 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 16-19 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 1.00 | 29-33 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 25 | 0.00 | 0.99 | 23-25 |
| 263 Sadi Carnot - Gómez Farias | 27 / 27 | 0.00 | 0.99 | 24-27 |
| 112 Av. Morelos-Abraham González | 20 / 20 | 0.00 | 0.99 | 17-20 |
| 113 General Prim-Versalles | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 6 / 6 | 0.01 | 0.98 | 3-6 |
| 256 Gómez Farías-Sadi Carnot | 21 / 21 | 0.00 | 0.98 | 16-21 |
| 255 José Rosas Moreno-Guillermo  | 29 / 30 | 0.00 | 0.93 | 27-30 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 555 (33/33) a 115 (2/22)
2. Llevar **11 bicis** de 260 (19/19) a 113 (0/14)
3. Llevar **18 bicis** de 098 (29/29) a 117 (4/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1991 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.201 | 0.099 |
| Persistencia | 0.200 | 0.090 |
| Persistencia 0/1 | 0.200 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 18:54 (hora de Ciudad de México).

## Último pronóstico: 17/12 18:54 a 19:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.8 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.77** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 1.00 | 32-34 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 1.00 | 31-33 |
| 048 Independencia - Azueta | 7 / 8 | 0.00 | 1.00 | 6-8 |
| 450 Ramos Arizpe- Av México Teno | 28 / 29 | 0.00 | 1.00 | 27-29 |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 1.00 | 16-19 |
| 270 De la República-Ponciano Arr | 26 / 29 | 0.00 | 1.00 | 27-29 |
| 086 Sullivan-Insurgentes | 15 / 16 | 0.00 | 0.99 | 12-16 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.98 | 22-25 |
| 256 Gómez Farías-Sadi Carnot | 18 / 22 | 0.00 | 0.66 | 16-22 |
| 118 Liverpool-Dinamarca | 2 / 15 | 0.63 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (33/33) a 107-108 (23/55)
2. Llevar **16 bicis** de 029 (34/34) a 098 (7/27)
3. Llevar **15 bicis** de 270 (26/29) a 003 (8/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2194 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.094 | 0.050 |
| Sin resincronizar | 0.196 | 0.105 |
| Persistencia | 0.193 | 0.096 |
| Persistencia 0/1 | 0.193 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

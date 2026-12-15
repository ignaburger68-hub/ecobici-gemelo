# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 08:23 (hora de Ciudad de México).

## Último pronóstico: 15/12 08:23 a 09:23

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 1.00 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 3 / 16 | 0.98 | 0.00 | 0-2 |
| 450 Ramos Arizpe- Av México Teno | 3 / 31 | 0.98 | 0.00 | 0-2 |
| 260 Av. Juárez-Balderas | 1 / 21 | 0.97 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 3 / 21 | 0.96 | 0.00 | 0-2 |
| 259 Tómas Alva Edison-Ponciano A | 6 / 26 | 0.94 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.86 | 14-19 |
| 555 Ribera de San Cosme - Insurg | 10 / 35 | 0.84 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 4 / 15 | 0.80 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 16 / 17 | 0.00 | 0.79 | 12-17 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 118 (18/19) a 085 (1/15)
2. Llevar **12 bicis** de 008 (16/17) a 086 (3/16)
3. Llevar **18 bicis** de 098 (28/30) a 450 (3/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2007 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.199 | 0.101 |
| Persistencia | 0.199 | 0.090 |
| Persistencia 0/1 | 0.199 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

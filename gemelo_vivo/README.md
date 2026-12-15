# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 08:09 (hora de Ciudad de México).

## Último pronóstico: 15/12 08:09 a 09:09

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
| 260 Av. Juárez-Balderas | 0 / 18 | 1.00 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 1 / 35 | 1.00 | 0.00 | 0-1 |
| 086 Sullivan-Insurgentes | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 5 / 28 | 0.98 | 0.00 | 0-1 |
| 256 Gómez Farías-Sadi Carnot | 5 / 20 | 0.96 | 0.00 | 0-2 |
| 259 Tómas Alva Edison-Ponciano A | 10 / 27 | 0.87 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 16 / 18 | 0.00 | 0.84 | 12-18 |
| 085 Rosas Moreno - Sullivan | 9 / 15 | 0.73 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 6 / 15 | 0.68 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 14 / 16 | 0.00 | 0.68 | 9-16 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 098 (28/30) a 555 (1/35)
2. Llevar **12 bicis** de 118 (16/18) a 086 (0/14)
3. Llevar **12 bicis** de 008 (14/16) a 450 (5/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2006 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.199 | 0.101 |
| Persistencia | 0.199 | 0.091 |
| Persistencia 0/1 | 0.199 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

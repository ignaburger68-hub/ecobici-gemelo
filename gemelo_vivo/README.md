# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 08:39 (hora de Ciudad de México).

## Último pronóstico: 09/12 08:39 a 09:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.3 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 259 Tómas Alva Edison-Ponciano A | 0 / 22 | 1.00 | 0.00 | 0-2 |
| 450 Ramos Arizpe- Av México Teno | 0 / 28 | 1.00 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 0 / 18 | 1.00 | 0.00 | 0-1 |
| 555 Ribera de San Cosme - Insurg | 0 / 31 | 1.00 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 2 / 27 | 0.99 | 0.00 | 0-1 |
| 270 De la República-Ponciano Arr | 2 / 27 | 0.99 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 0 / 19 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 2 / 10 | 0.98 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 1 / 12 | 0.96 | 0.00 | 0-4 |
| 107-108 Tolsa-Balderas | 0 / 53 | 0.93 | 0.00 | 4-13 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (25/29) a 270 (2/27)
2. Llevar **9 bicis** de 113 (9/13) a 259 (0/22)
3. Llevar **11 bicis** de 118 (14/16) a 555 (0/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1593 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.212 | 0.096 |
| Persistencia | 0.212 | 0.083 |
| Persistencia 0/1 | 0.212 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

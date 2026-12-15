# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 07:55 (hora de Ciudad de México).

## Último pronóstico: 15/12 07:54 a 08:54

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
| 086 Sullivan-Insurgentes | 0 / 14 | 1.00 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 1 / 34 | 1.00 | 0.00 | 0-2 |
| 260 Av. Juárez-Balderas | 5 / 18 | 0.93 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 8 / 28 | 0.91 | 0.00 | 0-1 |
| 118 Liverpool-Dinamarca | 14 / 18 | 0.00 | 0.91 | 13-18 |
| 026 Reforma - Versalles | 10 / 12 | 0.00 | 0.87 | 8-12 |
| 114 Lucerna-Abraham González | 1 / 22 | 0.77 | 0.00 | 2-12 |
| 256 Gómez Farías-Sadi Carnot | 10 / 21 | 0.71 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 4 / 21 | 0.66 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 12 / 25 | 0.62 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 118 (14/18) a 555 (1/34)
2. Llevar **10 bicis** de 026 (10/12) a 086 (0/14)
3. Llevar **18 bicis** de 098 (28/30) a 450 (8/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2005 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

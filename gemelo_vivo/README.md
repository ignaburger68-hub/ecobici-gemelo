# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 07:40 (hora de Ciudad de México).

## Último pronóstico: 15/12 07:40 a 08:40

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
| 086 Sullivan-Insurgentes | 2 / 15 | 0.93 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 11 / 18 | 0.00 | 0.75 | 14-18 |
| 555 Ribera de San Cosme - Insurg | 10 / 35 | 0.66 | 0.00 | 0-7 |
| 020 Reforma- Río Támesis | 13 / 18 | 0.00 | 0.62 | 9-18 |
| 450 Ramos Arizpe- Av México Teno | 11 / 27 | 0.61 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.56 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 4 / 20 | 0.56 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 12 / 15 | 0.00 | 0.54 | 10-15 |
| 116 Londres-Roma | 2 / 23 | 0.53 | 0.01 | 3-15 |
| 026 Reforma - Versalles | 7 / 11 | 0.03 | 0.50 | 5-11 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 118 (11/18) a 086 (2/15)
2. Llevar **10 bicis** de 020 (13/18) a 555 (10/35)
3. Llevar **9 bicis** de 008 (12/15) a 450 (11/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2004 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

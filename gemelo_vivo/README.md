# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 15:17 (hora de Ciudad de México).

## Último pronóstico: 15/12 15:17 a 16:17

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.0 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 12 | 1.00 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 0 / 17 | 1.00 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 18 | 0.99 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 1 / 13 | 0.98 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 1 / 29 | 0.93 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.92 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 25 | 0.89 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.89 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 116 (19/21) a 010 (0/23)
2. Llevar **16 bicis** de 098 (24/28) a 555 (1/29)
3. Llevar **10 bicis** de 117 (24/28) a 026 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2036 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.048 |
| Sin resincronizar | 0.200 | 0.101 |
| Persistencia | 0.199 | 0.091 |
| Persistencia 0/1 | 0.199 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

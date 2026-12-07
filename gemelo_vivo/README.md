# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 15:34 (hora de Ciudad de México).

## Último pronóstico: 07/12 15:34 a 16:34

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.99 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.88 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.84 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.84 | 0.00 | 0-7 |
| 450 Ramos Arizpe- Av México Teno | 1 / 29 | 0.83 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 16 / 17 | 0.00 | 0.74 | 11-17 |
| 555 Ribera de San Cosme - Insurg | 2 / 29 | 0.72 | 0.00 | 1-10 |
| 114 Lucerna-Abraham González | 17 / 20 | 0.00 | 0.66 | 13-20 |
| 115 Roma-Dinamarca | 3 / 24 | 0.54 | 0.00 | 0-9 |
| 117 Londres-Nápoles | 27 / 29 | 0.00 | 0.51 | 17-27 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 114 (17/20) a 118 (1/18)
2. Llevar **8 bicis** de 008 (16/17) a 263 (0/28)
3. Llevar **10 bicis** de 119 (22/24) a 041 (1/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1478 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.217 | 0.094 |
| Persistencia | 0.219 | 0.079 |
| Persistencia 0/1 | 0.219 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

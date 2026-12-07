# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 15:19 (hora de Ciudad de México).

## Último pronóstico: 07/12 15:19 a 16:19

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
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.99 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.98 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 0 / 19 | 0.95 | 0.00 | 1-8 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.81 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 16 / 17 | 0.00 | 0.71 | 10-17 |
| 113 General Prim-Versalles | 11 / 12 | 0.02 | 0.71 | 5-12 |
| 114 Lucerna-Abraham González | 18 / 20 | 0.00 | 0.69 | 15-20 |
| 260 Av. Juárez-Balderas | 2 / 19 | 0.62 | 0.00 | 1-10 |
| 026 Reforma - Versalles | 11 / 12 | 0.04 | 0.62 | 3-11 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.61 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 114 (18/20) a 118 (0/18)
2. Llevar **8 bicis** de 008 (16/17) a 263 (0/28)
3. Llevar **5 bicis** de 113 (11/12) a 085 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1477 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 16:16 (hora de Ciudad de México).

## Último pronóstico: 07/12 16:16 a 17:16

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
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.99 | 12-17 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.98 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 21 / 21 | 0.00 | 0.97 | 16-21 |
| 116 Londres-Roma | 22 / 22 | 0.00 | 0.97 | 16-22 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.96 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.82 | 0.00 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 1 / 29 | 0.62 | 0.00 | 0-7 |
| 119 Turín-Abraham González | 21 / 24 | 0.00 | 0.57 | 16-24 |
| 029 Reforma - Bucareli | 2 / 31 | 0.54 | 0.00 | 1-9 |
| 026 Reforma - Versalles | 4 / 12 | 0.48 | 0.01 | 0-7 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 008 (17/17) a 041 (0/30)
2. Llevar **8 bicis** de 116 (22/22) a 085 (0/14)
3. Llevar **10 bicis** de 114 (21/21) a 256 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1481 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.217 | 0.094 |
| Persistencia | 0.218 | 0.079 |
| Persistencia 0/1 | 0.218 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

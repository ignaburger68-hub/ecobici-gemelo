# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 16:31 (hora de Ciudad de México).

## Último pronóstico: 07/12 16:30 a 17:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.99 | 11-17 |
| 114 Lucerna-Abraham González | 21 / 21 | 0.00 | 0.99 | 14-20 |
| 116 Londres-Roma | 21 / 22 | 0.00 | 0.89 | 18-22 |
| 119 Turín-Abraham González | 22 / 23 | 0.00 | 0.87 | 16-23 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.84 | 0.00 | 0-7 |
| 555 Ribera de San Cosme - Insurg | 1 / 31 | 0.76 | 0.00 | 2-15 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.69 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 3 / 12 | 0.59 | 0.02 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 3 / 30 | 0.49 | 0.00 | 0-9 |
| 255 José Rosas Moreno-Guillermo  | 2 / 30 | 0.44 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 008 (17/17) a 256 (1/19)
2. Llevar **12 bicis** de 116 (21/22) a 555 (1/31)
3. Llevar **11 bicis** de 114 (21/21) a 041 (3/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1482 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

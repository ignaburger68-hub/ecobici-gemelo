# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 16:02 (hora de Ciudad de México).

## Último pronóstico: 07/12 16:02 a 17:02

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
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.97 | 0.01 | 0-7 |
| 114 Lucerna-Abraham González | 21 / 21 | 0.00 | 0.97 | 16-21 |
| 119 Turín-Abraham González | 22 / 23 | 0.00 | 0.87 | 17-23 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.78 | 0.00 | 0-9 |
| 118 Liverpool-Dinamarca | 3 / 18 | 0.69 | 0.00 | 0-7 |
| 255 José Rosas Moreno-Guillermo  | 1 / 30 | 0.62 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 3 / 12 | 0.55 | 0.01 | 0-6 |
| 117 Londres-Nápoles | 27 / 28 | 0.00 | 0.45 | 15-27 |
| 555 Ribera de San Cosme - Insurg | 2 / 32 | 0.36 | 0.00 | 1-14 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 008 (17/17) a 041 (1/30)
2. Llevar **9 bicis** de 119 (22/23) a 118 (3/18)
3. Llevar **7 bicis** de 114 (21/21) a 085 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1480 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

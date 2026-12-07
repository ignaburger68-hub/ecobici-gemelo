# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 13:40 (hora de Ciudad de México).

## Último pronóstico: 07/12 13:40 a 14:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 0.98 | 16-22 |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.98 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.98 | 9-13 |
| 555 Ribera de San Cosme - Insurg | 0 / 32 | 0.97 | 0.00 | 0-9 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.96 | 0.00 | 0-8 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.92 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 1 / 10 | 0.86 | 0.02 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.80 | 0.01 | 0-9 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.77 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.76 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (13/13) a 041 (1/30)
2. Llevar **13 bicis** de 114 (22/22) a 555 (0/32)
3. Llevar **12 bicis** de 117 (27/29) a 263 (0/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1470 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.217 | 0.095 |
| Persistencia | 0.219 | 0.079 |
| Persistencia 0/1 | 0.219 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

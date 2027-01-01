# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 20:08 (hora de Ciudad de México).

## Último pronóstico: 31/12 20:08 a 21:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.0 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 19 | 1.00 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 20 | 0.97 | 0.00 | 0-3 |
| 031 Hamburgo - Insurgentes | 1 / 35 | 0.80 | 0.00 | 0-3 |
| 116 Londres-Roma | 1 / 22 | 0.79 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 1 / 12 | 0.74 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 2 / 25 | 0.66 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 11 / 12 | 0.00 | 0.59 | 9-12 |
| 270 De la República-Ponciano Arr | 2 / 31 | 0.49 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 3 / 26 | 0.33 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 008 (11/12) a 031 (1/35)
2. Llevar **9 bicis** de 107-108 (35/55) a 116 (1/22)
3. Llevar **5 bicis** de 086 (9/17) a 118 (0/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3196 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.088 |
| Persistencia 0/1 | 0.162 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

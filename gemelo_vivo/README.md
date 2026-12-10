# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 15:38 (hora de Ciudad de México).

## Último pronóstico: 10/12 15:38 a 16:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.99 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 34 / 34 | 0.00 | 0.98 | 26-34 |
| 112 Av. Morelos-Abraham González | 0 / 19 | 0.97 | 0.00 | 1-8 |
| 117 Londres-Nápoles | 29 / 29 | 0.00 | 0.96 | 16-27 |
| 256 Gómez Farías-Sadi Carnot | 0 / 19 | 0.96 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.95 | 10-18 |
| 263 Sadi Carnot - Gómez Farias | 1 / 28 | 0.89 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 2 / 22 | 0.78 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 11 / 12 | 0.04 | 0.77 | 5-12 |
| 029 Reforma - Bucareli | 32 / 34 | 0.00 | 0.74 | 23-33 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 031 (34/34) a 085 (0/14)
2. Llevar **17 bicis** de 029 (32/34) a 270 (7/29)
3. Llevar **9 bicis** de 118 (19/19) a 115 (2/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1694 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.209 | 0.095 |
| Persistencia | 0.207 | 0.085 |
| Persistencia 0/1 | 0.207 | 0.085 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

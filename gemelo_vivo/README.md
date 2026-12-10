# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 15:24 (hora de Ciudad de México).

## Último pronóstico: 10/12 15:24 a 16:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 1 / 22 | 0.86 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 3 / 29 | 0.85 | 0.00 | 0-3 |
| 112 Av. Morelos-Abraham González | 1 / 19 | 0.81 | 0.00 | 1-8 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.79 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 10 / 12 | 0.01 | 0.75 | 5-12 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.68 | 10-18 |
| 263 Sadi Carnot - Gómez Farias | 2 / 28 | 0.67 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.60 | 0.00 | 0-8 |
| 116 Londres-Roma | 18 / 20 | 0.00 | 0.57 | 11-19 |
| 029 Reforma - Bucareli | 30 / 34 | 0.00 | 0.54 | 24-33 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 029 (30/34) a 270 (3/29)
2. Llevar **13 bicis** de 031 (30/34) a 010 (1/22)
3. Llevar **5 bicis** de 086 (10/12) a 085 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1693 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.209 | 0.095 |
| Persistencia | 0.207 | 0.084 |
| Persistencia 0/1 | 0.207 | 0.084 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

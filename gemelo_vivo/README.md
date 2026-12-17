# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 13:53 (hora de Ciudad de México).

## Último pronóstico: 17/12 13:53 a 14:53

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 15 | 0.99 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.98 | 7-14 |
| 012 Río Lerma - Villalongín | 0 / 12 | 0.98 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.98 | 0.00 | 0-7 |
| 119 Turín-Abraham González | 26 / 28 | 0.00 | 0.85 | 23-28 |
| 029 Reforma - Bucareli | 27 / 29 | 0.00 | 0.80 | 23-29 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.77 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.71 | 0.01 | 1-10 |
| 085 Rosas Moreno - Sullivan | 2 / 12 | 0.57 | 0.02 | 0-8 |
| 115 Roma-Dinamarca | 23 / 25 | 0.00 | 0.53 | 16-24 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 119 (26/28) a 012 (0/12)
2. Llevar **10 bicis** de 029 (27/29) a 026 (0/15)
3. Llevar **7 bicis** de 113 (14/14) a 256 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2173 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.197 | 0.104 |
| Persistencia | 0.194 | 0.095 |
| Persistencia 0/1 | 0.194 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 13:11 (hora de Ciudad de México).

## Último pronóstico: 09/12 13:11 a 14:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 0.99 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 12 / 13 | 0.00 | 0.89 | 8-13 |
| 041 Reforma - Av. de la Repúblic | 3 / 30 | 0.75 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 9 / 11 | 0.00 | 0.61 | 6-11 |
| 048 Independencia - Azueta | 2 / 9 | 0.50 | 0.07 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 3 / 20 | 0.50 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 6 / 22 | 0.47 | 0.00 | 0-8 |
| 086 Sullivan-Insurgentes | 4 / 10 | 0.42 | 0.09 | 0-8 |
| 255 José Rosas Moreno-Guillermo  | 3 / 28 | 0.41 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 19 / 23 | 0.00 | 0.35 | 16-23 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (12/13) a 041 (3/30)
2. Llevar **5 bicis** de 026 (9/11) a 263 (0/27)
3. Llevar **9 bicis** de 114 (19/23) a 010 (6/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1612 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.211 | 0.082 |
| Persistencia 0/1 | 0.211 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

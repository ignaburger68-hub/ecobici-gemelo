# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 14:42 (hora de Ciudad de México).

## Último pronóstico: 14/12 14:42 a 15:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.9 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 0.99 | 25-32 |
| 020 Reforma- Río Támesis | 0 / 17 | 0.98 | 0.00 | 0-6 |
| 255 José Rosas Moreno-Guillermo  | 0 / 32 | 0.97 | 0.00 | 0-6 |
| 119 Turín-Abraham González | 27 / 29 | 0.00 | 0.90 | 22-29 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.85 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 2 / 24 | 0.80 | 0.00 | 0-7 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.79 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.79 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 2 / 17 | 0.73 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.72 | 8-17 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 029 (32/32) a 256 (2/23)
2. Llevar **14 bicis** de 119 (27/29) a 010 (2/24)
3. Llevar **9 bicis** de 116 (19/23) a 020 (0/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1963 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.097 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

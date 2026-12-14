# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 13:45 (hora de Ciudad de México).

## Último pronóstico: 14/12 13:45 a 14:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.1 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.98 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.94 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.89 | 11-17 |
| 010 Reforma - Ramírez | 1 / 23 | 0.89 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.86 | 9-15 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.77 | 0.07 | 2-12 |
| 008 Reforma - General Prim | 1 / 17 | 0.76 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 1 / 17 | 0.75 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 12 / 13 | 0.02 | 0.75 | 5-13 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 118 (16/17) a 041 (1/28)
2. Llevar **12 bicis** de 116 (20/23) a 010 (1/23)
3. Llevar **8 bicis** de 113 (14/15) a 263 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1959 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

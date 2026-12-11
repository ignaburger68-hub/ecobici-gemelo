# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 06:08 (hora de Ciudad de México).

## Último pronóstico: 11/12 06:08 a 07:08

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.7 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 22 | 1.00 | 0.00 | 0-1 |
| 086 Sullivan-Insurgentes | 0 / 10 | 0.99 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 26 / 26 | 0.00 | 0.98 | 23-26 |
| 031 Hamburgo - Insurgentes | 0 / 31 | 0.98 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 0 / 22 | 0.98 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.69 | 0.00 | 1-8 |
| 113 General Prim-Versalles | 1 / 13 | 0.59 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 24 / 26 | 0.00 | 0.44 | 22-26 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.39 | 24-28 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 010 (12/25) a 086 (0/10)
2. Llevar **12 bicis** de 270 (24/26) a 114 (0/22)
3. Llevar **6 bicis** de 012 (9/12) a 020 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1728 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.047 |
| Sin resincronizar | 0.208 | 0.096 |
| Persistencia | 0.205 | 0.087 |
| Persistencia 0/1 | 0.205 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

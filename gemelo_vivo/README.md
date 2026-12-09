# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 17:03 (hora de Ciudad de México).

## Último pronóstico: 09/12 17:03 a 18:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 16 | 1.00 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 0 / 18 | 0.99 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 1 / 22 | 0.99 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 0.98 | 0.00 | 1-7 |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 0.98 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 10 / 10 | 0.04 | 0.98 | 4-10 |
| 450 Ramos Arizpe- Av México Teno | 0 / 27 | 0.96 | 0.00 | 0-8 |
| 114 Lucerna-Abraham González | 22 / 22 | 0.00 | 0.94 | 14-22 |
| 008 Reforma - General Prim | 1 / 15 | 0.91 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 1 / 27 | 0.88 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 086 (10/10) a 115 (0/16)
2. Llevar **14 bicis** de 114 (22/22) a 010 (1/22)
3. Llevar **8 bicis** de 116 (13/18) a 020 (0/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1628 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.212 | 0.095 |
| Persistencia | 0.210 | 0.082 |
| Persistencia 0/1 | 0.210 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

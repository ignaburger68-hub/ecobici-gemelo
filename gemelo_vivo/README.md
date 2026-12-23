# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 16:05 (hora de Ciudad de México).

## Último pronóstico: 23/12 16:05 a 17:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.0 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 25 | 0.99 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 1 / 25 | 0.96 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 21 | 0.96 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.93 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 1 / 15 | 0.91 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 1 / 16 | 0.89 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.84 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.78 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.74 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 031 (31/33) a 115 (0/25)
2. Llevar **10 bicis** de 260 (16/21) a 041 (1/30)
3. Llevar **12 bicis** de 450 (20/31) a 010 (1/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2610 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.185 | 0.107 |
| Persistencia | 0.181 | 0.095 |
| Persistencia 0/1 | 0.181 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

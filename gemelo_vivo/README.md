# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 06:49 (hora de Ciudad de México).

## Último pronóstico: 20/12 06:49 a 07:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.5 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.99 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 0.99 | 28-31 |
| 003 Reforma - Insurgentes | 0 / 19 | 0.98 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 1 / 13 | 0.41 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 2 / 19 | 0.37 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 3 / 13 | 0.14 | 0.00 | 1-5 |
| 256 Gómez Farías-Sadi Carnot | 5 / 23 | 0.09 | 0.00 | 1-6 |
| 010 Reforma - Ramírez | 3 / 26 | 0.07 | 0.00 | 1-6 |
| 115 Roma-Dinamarca | 3 / 24 | 0.05 | 0.00 | 2-6 |
| 020 Reforma- Río Támesis | 4 / 19 | 0.04 | 0.00 | 2-6 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 270 (31/31) a 086 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2358 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

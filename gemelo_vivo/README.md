# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 08:31 (hora de Ciudad de México).

## Último pronóstico: 21/12 08:30 a 09:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 15 / 15 | 0.00 | 1.00 | 11-15 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.97 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.97 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.89 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.81 | 0.00 | 1-8 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.78 | 0.00 | 0-7 |
| 020 Reforma- Río Támesis | 2 / 20 | 0.76 | 0.00 | 1-9 |
| 113 General Prim-Versalles | 8 / 15 | 0.00 | 0.59 | 9-15 |
| 114 Lucerna-Abraham González | 9 / 23 | 0.00 | 0.49 | 15-23 |
| 012 Río Lerma - Villalongín | 4 / 14 | 0.29 | 0.04 | 2-11 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 026 (15/15) a 256 (1/22)
2. Llevar **8 bicis** de 114 (9/23) a 263 (1/29)
3. Llevar **7 bicis** de 113 (8/15) a 041 (1/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2436 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.108 |
| Persistencia | 0.187 | 0.097 |
| Persistencia 0/1 | 0.187 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

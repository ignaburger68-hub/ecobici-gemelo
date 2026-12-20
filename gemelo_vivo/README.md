# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 21:51 (hora de Ciudad de México).

## Último pronóstico: 19/12 21:51 a 22:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.99 | 15-19 |
| 026 Reforma - Versalles | 0 / 14 | 0.95 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.76 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 1 / 26 | 0.67 | 0.00 | 0-7 |
| 031 Hamburgo - Insurgentes | 2 / 36 | 0.48 | 0.00 | 0-9 |
| 003 Reforma - Insurgentes | 2 / 31 | 0.39 | 0.00 | 0-9 |
| 048 Independencia - Azueta | 5 / 10 | 0.02 | 0.20 | 3-10 |
| 086 Sullivan-Insurgentes | 3 / 16 | 0.17 | 0.02 | 1-11 |
| 115 Roma-Dinamarca | 4 / 24 | 0.17 | 0.00 | 1-8 |
| 119 Turín-Abraham González | 25 / 29 | 0.00 | 0.16 | 21-28 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 118 (19/19) a 026 (0/14)
2. Llevar **10 bicis** de 119 (25/29) a 256 (1/23)
3. Llevar **10 bicis** de 450 (23/30) a 010 (1/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2350 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

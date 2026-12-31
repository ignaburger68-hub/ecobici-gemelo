# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 21:22 (hora de Ciudad de México).

## Último pronóstico: 30/12 21:22 a 22:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.0 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 27 / 27 | 0.00 | 0.98 | 23-27 |
| 020 Reforma- Río Támesis | 22 / 22 | 0.00 | 0.98 | 18-22 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.98 | 14-19 |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 0.97 | 13-17 |
| 115 Roma-Dinamarca | 23 / 23 | 0.00 | 0.96 | 16-23 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.66 | 5-10 |
| 256 Gómez Farías-Sadi Carnot | 21 / 22 | 0.00 | 0.66 | 16-22 |
| 010 Reforma - Ramírez | 2 / 26 | 0.64 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 14 / 15 | 0.00 | 0.63 | 11-15 |
| 026 Reforma - Versalles | 2 / 14 | 0.50 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 086 (17/17) a 010 (2/26)
2. Llevar **7 bicis** de 115 (23/23) a 026 (2/14)
3. Llevar **8 bicis** de 020 (22/22) a 031 (12/36)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3130 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.174 | 0.107 |
| Persistencia | 0.164 | 0.090 |
| Persistencia 0/1 | 0.164 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

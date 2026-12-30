# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 16:50 (hora de Ciudad de México).

## Último pronóstico: 30/12 16:50 a 17:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.2 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.99 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.66 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 3 / 23 | 0.66 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 3 / 27 | 0.61 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 9 / 11 | 0.01 | 0.60 | 5-11 |
| 270 De la República-Ponciano Arr | 3 / 31 | 0.49 | 0.00 | 1-11 |
| 114 Lucerna-Abraham González | 21 / 23 | 0.00 | 0.39 | 15-22 |
| 026 Reforma - Versalles | 4 / 13 | 0.35 | 0.01 | 0-7 |
| 086 Sullivan-Insurgentes | 8 / 16 | 0.01 | 0.33 | 7-16 |
| 260 Av. Juárez-Balderas | 12 / 19 | 0.00 | 0.24 | 9-18 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 048 (9/11) a 256 (0/23)
2. Llevar **10 bicis** de 114 (21/23) a 115 (3/23)
3. Llevar **9 bicis** de 555 (18/31) a 041 (3/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3111 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.175 | 0.107 |
| Persistencia | 0.164 | 0.089 |
| Persistencia 0/1 | 0.164 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

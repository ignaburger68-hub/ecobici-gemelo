# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 15:10 (hora de Ciudad de México).

## Último pronóstico: 30/12 15:10 a 16:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 0.99 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.97 | 9-15 |
| 031 Hamburgo - Insurgentes | 35 / 36 | 0.00 | 0.71 | 28-36 |
| 115 Roma-Dinamarca | 4 / 23 | 0.69 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 2 / 23 | 0.65 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.64 | 0.00 | 0-8 |
| 010 Reforma - Ramírez | 3 / 27 | 0.57 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.55 | 25-31 |
| 003 Reforma - Insurgentes | 3 / 29 | 0.42 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 9 / 11 | 0.03 | 0.39 | 3-11 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 031 (35/36) a 041 (0/27)
2. Llevar **8 bicis** de 012 (15/15) a 115 (4/23)
3. Llevar **13 bicis** de 117 (29/31) a 010 (3/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3104 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

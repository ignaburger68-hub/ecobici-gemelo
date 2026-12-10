# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 16:21 (hora de Ciudad de México).

## Último pronóstico: 10/12 16:21 a 17:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.77** y las **devoluciones por 0.82** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 12 | 1.00 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 10 / 11 | 0.00 | 0.97 | 7-11 |
| 010 Reforma - Ramírez | 1 / 23 | 0.92 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 8 / 9 | 0.04 | 0.75 | 3-9 |
| 256 Gómez Farías-Sadi Carnot | 2 / 19 | 0.70 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 2 / 15 | 0.67 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 3 / 14 | 0.54 | 0.01 | 0-7 |
| 031 Hamburgo - Insurgentes | 31 / 34 | 0.00 | 0.47 | 23-33 |
| 117 Londres-Nápoles | 28 / 29 | 0.00 | 0.47 | 16-27 |
| 263 Sadi Carnot - Gómez Farias | 1 / 28 | 0.43 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 086 (10/11) a 010 (1/23)
2. Llevar **8 bicis** de 029 (30/34) a 026 (0/12)
3. Llevar **10 bicis** de 031 (31/34) a 256 (2/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1697 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.046 |
| Sin resincronizar | 0.209 | 0.095 |
| Persistencia | 0.207 | 0.085 |
| Persistencia 0/1 | 0.207 | 0.085 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

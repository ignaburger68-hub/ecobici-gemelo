# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 17:48 (hora de Ciudad de México).

## Último pronóstico: 01/01 17:48 a 18:48

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.1 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 21 | 0.98 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.97 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 1 / 11 | 0.81 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 2 / 23 | 0.55 | 0.00 | 0-7 |
| 263 Sadi Carnot - Gómez Farias | 1 / 25 | 0.47 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 2 / 30 | 0.41 | 0.00 | 1-9 |
| 010 Reforma - Ramírez | 4 / 25 | 0.15 | 0.00 | 1-8 |
| 450 Ramos Arizpe- Av México Teno | 20 / 27 | 0.00 | 0.15 | 18-27 |
| 048 Independencia - Azueta | 4 / 10 | 0.14 | 0.04 | 1-8 |
| 012 Río Lerma - Villalongín | 8 / 12 | 0.01 | 0.13 | 5-11 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 450 (20/27) a 112 (0/21)
2. Llevar **6 bicis** de 003 (19/29) a 026 (1/11)
3. Llevar **8 bicis** de 107-108 (32/55) a 256 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3258 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.046 |
| Sin resincronizar | 0.172 | 0.106 |
| Persistencia | 0.160 | 0.087 |
| Persistencia 0/1 | 0.160 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

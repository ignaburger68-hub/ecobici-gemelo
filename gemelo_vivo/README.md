# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 17:34 (hora de Ciudad de México).

## Último pronóstico: 01/01 17:34 a 18:34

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
| 041 Reforma - Av. de la Repúblic | 0 / 22 | 0.99 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 0 / 21 | 0.99 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 0 / 25 | 0.99 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.97 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 1 / 11 | 0.86 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 1 / 30 | 0.58 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 2 / 24 | 0.57 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 3 / 11 | 0.19 | 0.01 | 1-6 |
| 048 Independencia - Azueta | 4 / 10 | 0.12 | 0.04 | 1-8 |
| 085 Rosas Moreno - Sullivan | 4 / 11 | 0.10 | 0.02 | 1-8 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 450 (18/27) a 041 (0/22)
2. Llevar **7 bicis** de 003 (18/29) a 026 (1/11)
3. Llevar **9 bicis** de 107-108 (32/55) a 112 (0/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3257 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

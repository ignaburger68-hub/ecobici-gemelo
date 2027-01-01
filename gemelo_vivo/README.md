# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 16:50 (hora de Ciudad de México).

## Último pronóstico: 01/01 16:50 a 17:50

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.8 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 13 / 14 | 0.00 | 0.82 | 10-14 |
| 026 Reforma - Versalles | 1 / 11 | 0.65 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 12 / 13 | 0.00 | 0.63 | 9-13 |
| 048 Independencia - Azueta | 1 / 10 | 0.58 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 1 / 25 | 0.46 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 3 / 24 | 0.32 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 2 / 11 | 0.28 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 3 / 21 | 0.24 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 5 / 20 | 0.12 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 260 (13/14) a 256 (0/22)
2. Llevar **5 bicis** de 113 (12/13) a 026 (1/11)
3. Llevar **3 bicis** de 086 (9/17) a 048 (1/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3254 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

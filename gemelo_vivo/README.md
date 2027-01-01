# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 16:36 (hora de Ciudad de México).

## Último pronóstico: 01/01 16:36 a 17:36

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.8 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 0 / 25 | 0.99 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 13 / 14 | 0.00 | 0.74 | 10-14 |
| 026 Reforma - Versalles | 1 / 11 | 0.65 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 1 / 10 | 0.58 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 2 / 19 | 0.48 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 11 / 13 | 0.00 | 0.38 | 8-13 |
| 010 Reforma - Ramírez | 3 / 25 | 0.35 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 2 / 11 | 0.33 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 3 / 21 | 0.23 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 260 (13/14) a 256 (0/22)
2. Llevar **5 bicis** de 113 (11/13) a 263 (0/25)
3. Llevar **4 bicis** de 086 (9/17) a 026 (1/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3253 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

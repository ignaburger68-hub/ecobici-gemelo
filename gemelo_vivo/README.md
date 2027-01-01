# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 15:53 (hora de Ciudad de México).

## Último pronóstico: 01/01 15:53 a 16:53

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.8 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 24 | 0.99 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 13 / 14 | 0.00 | 0.81 | 10-14 |
| 026 Reforma - Versalles | 1 / 11 | 0.74 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 1 / 25 | 0.69 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 1 / 11 | 0.62 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.61 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 1 / 26 | 0.52 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 3 / 30 | 0.37 | 0.00 | 0-6 |
| 112 Av. Morelos-Abraham González | 2 / 21 | 0.33 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 260 (13/14) a 041 (0/24)
2. Llevar **5 bicis** de 113 (10/13) a 048 (0/10)
3. Llevar **6 bicis** de 086 (13/17) a 010 (1/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3250 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 13:45 (hora de Ciudad de México).

## Último pronóstico: 01/01 13:45 a 14:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.1 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 1 / 24 | 0.88 | 0.00 | 0-2 |
| 029 Reforma - Bucareli | 1 / 30 | 0.73 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 1 / 11 | 0.70 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 26 | 0.68 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 2 / 21 | 0.61 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.60 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 3 / 11 | 0.32 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 3 / 10 | 0.30 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 2 / 26 | 0.23 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 107-108 (29/55) a 010 (0/25)
2. Llevar **12 bicis** de 003 (19/29) a 041 (1/24)
3. Llevar **6 bicis** de 086 (13/17) a 029 (1/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3241 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

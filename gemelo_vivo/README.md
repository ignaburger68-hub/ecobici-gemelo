# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 06:06 (hora de Ciudad de México).

## Último pronóstico: 01/01 06:06 a 07:06

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.1 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 1.00 | 0.00 | 0-2 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 26 | 1.00 | 0.00 | 0-1 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 1.00 | 11-13 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.98 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 25 | 0.98 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 25 | 0.97 | 0.00 | 1-8 |
| 270 De la República-Ponciano Arr | 1 / 30 | 0.47 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.44 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 16 / 17 | 0.00 | 0.43 | 10-16 |
| 263 Sadi Carnot - Gómez Farias | 2 / 26 | 0.26 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (13/13) a 256 (0/22)
2. Llevar **6 bicis** de 086 (16/17) a 259 (0/26)
3. Llevar **5 bicis** de 008 (8/10) a 041 (0/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3212 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.046 |
| Sin resincronizar | 0.173 | 0.106 |
| Persistencia | 0.161 | 0.088 |
| Persistencia 0/1 | 0.161 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

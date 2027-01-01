# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 22:03 (hora de Ciudad de México).

## Último pronóstico: 31/12 22:03 a 23:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.2 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 26 | 0.98 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 1 / 12 | 0.63 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 1 / 26 | 0.61 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.53 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 1 / 20 | 0.43 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 2 / 30 | 0.37 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 10 / 12 | 0.00 | 0.21 | 9-12 |
| 012 Río Lerma - Villalongín | 11 / 13 | 0.00 | 0.16 | 9-12 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 086 (17/17) a 118 (0/19)
2. Llevar **6 bicis** de 008 (10/12) a 041 (1/26)
3. Llevar **3 bicis** de 260 (10/14) a 259 (0/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3204 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.046 |
| Sin resincronizar | 0.173 | 0.106 |
| Persistencia | 0.162 | 0.088 |
| Persistencia 0/1 | 0.162 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

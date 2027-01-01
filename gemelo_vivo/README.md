# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 09:56 (hora de Ciudad de México).

## Último pronóstico: 01/01 09:56 a 10:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.2 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 21 | 1.00 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.99 | 10-13 |
| 041 Reforma - Av. de la Repúblic | 0 / 24 | 0.99 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 026 Reforma - Versalles | 1 / 11 | 0.57 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 26 | 0.52 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.44 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 11 / 13 | 0.00 | 0.34 | 9-13 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.29 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 113 (13/13) a 112 (0/21)
2. Llevar **10 bicis** de 086 (17/17) a 041 (0/24)
3. Llevar **6 bicis** de 012 (11/13) a 260 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3225 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

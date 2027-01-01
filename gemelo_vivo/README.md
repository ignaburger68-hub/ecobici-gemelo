# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 08:02 (hora de Ciudad de México).

## Último pronóstico: 01/01 08:02 a 09:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.8 °C** · sin lluvia · viento 2 km/h · día hábil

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
| 041 Reforma - Av. de la Repúblic | 0 / 24 | 0.99 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 25 | 0.96 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 12 / 13 | 0.00 | 0.84 | 10-13 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 26 | 0.84 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 1 / 30 | 0.78 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.54 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 1 / 11 | 0.47 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 2 / 14 | 0.41 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 2 / 26 | 0.41 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (12/13) a 256 (0/22)
2. Llevar **5 bicis** de 008 (8/10) a 041 (0/24)
3. Llevar **7 bicis** de 086 (14/17) a 259 (1/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3217 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 01/01/2027 07:33 (hora de Ciudad de México).

## Último pronóstico: 01/01 07:33 a 08:33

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
| 259 Tómas Alva Edison-Ponciano A | 0 / 26 | 1.00 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 0 / 24 | 1.00 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 1.00 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 0 / 25 | 0.98 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.98 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 12 / 13 | 0.00 | 0.82 | 11-13 |
| 260 Av. Juárez-Balderas | 2 / 14 | 0.78 | 0.00 | 0-3 |
| 112 Av. Morelos-Abraham González | 1 / 21 | 0.68 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 2 / 30 | 0.63 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 1 / 11 | 0.47 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (12/13) a 259 (0/26)
2. Llevar **6 bicis** de 008 (8/10) a 256 (0/22)
3. Llevar **7 bicis** de 086 (15/17) a 041 (0/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3215 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

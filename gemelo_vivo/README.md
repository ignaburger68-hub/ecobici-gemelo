# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 14:40 (hora de Ciudad de México).

## Último pronóstico: 29/12 14:40 a 15:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 20 | 0.99 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 22 | 0.98 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.98 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 0 / 10 | 0.98 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 36 / 37 | 0.00 | 0.89 | 29-37 |
| 010 Reforma - Ramírez | 1 / 26 | 0.88 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 1 / 15 | 0.84 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.83 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.82 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.70 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 031 (36/37) a 114 (0/23)
2. Llevar **14 bicis** de 098 (28/29) a 010 (1/26)
3. Llevar **11 bicis** de 117 (28/31) a 020 (0/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3031 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.177 | 0.107 |
| Persistencia | 0.167 | 0.090 |
| Persistencia 0/1 | 0.167 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

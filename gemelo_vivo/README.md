# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 19:11 (hora de Ciudad de México).

## Último pronóstico: 31/12 19:11 a 20:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.6 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 24 | 0.99 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 0 / 12 | 0.98 | 0.00 | 0-3 |
| 112 Av. Morelos-Abraham González | 1 / 22 | 0.81 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.78 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 2 / 31 | 0.77 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.74 | 0.00 | 0-4 |
| 116 Londres-Roma | 2 / 22 | 0.62 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 26 | 0.60 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 2 / 13 | 0.55 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 008 (11/12) a 010 (0/24)
2. Llevar **6 bicis** de 086 (11/16) a 026 (0/12)
3. Llevar **15 bicis** de 107-108 (37/54) a 270 (2/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3192 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.089 |
| Persistencia 0/1 | 0.162 | 0.089 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

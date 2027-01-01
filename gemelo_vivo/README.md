# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 19:39 (hora de Ciudad de México).

## Último pronóstico: 31/12 19:39 a 20:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.0 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 1.00 | 0.00 | 0-2 |
| 116 Londres-Roma | 0 / 22 | 1.00 | 0.00 | 0-2 |
| 008 Reforma - General Prim | 12 / 12 | 0.00 | 0.97 | 8-12 |
| 026 Reforma - Versalles | 1 / 12 | 0.86 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.75 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.69 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 2 / 35 | 0.68 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.67 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 26 | 0.45 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 3 / 26 | 0.41 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 008 (12/12) a 010 (0/25)
2. Llevar **13 bicis** de 107-108 (38/55) a 116 (0/22)
3. Llevar **7 bicis** de 107-108 (38/55) a 026 (1/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3194 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.088 |
| Persistencia 0/1 | 0.162 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

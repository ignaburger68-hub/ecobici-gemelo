# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 20:22 (hora de Ciudad de México).

## Último pronóstico: 31/12 20:22 a 21:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.0 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.99 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 1 / 12 | 0.80 | 0.00 | 0-3 |
| 116 Londres-Roma | 1 / 22 | 0.71 | 0.00 | 0-4 |
| 031 Hamburgo - Insurgentes | 2 / 35 | 0.66 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 26 | 0.65 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 26 | 0.62 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 11 / 12 | 0.00 | 0.61 | 9-12 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.51 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 3 / 25 | 0.39 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 008 (11/12) a 026 (1/12)
2. Llevar **8 bicis** de 086 (13/17) a 256 (0/23)
3. Llevar **9 bicis** de 107-108 (34/55) a 041 (1/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3197 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

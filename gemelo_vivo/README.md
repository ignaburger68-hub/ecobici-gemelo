# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 19:54 (hora de Ciudad de México).

## Último pronóstico: 31/12 19:53 a 20:53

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
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-2 |
| 116 Londres-Roma | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 031 Hamburgo - Insurgentes | 0 / 35 | 0.99 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 1 / 12 | 0.77 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 11 / 12 | 0.00 | 0.61 | 9-12 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.57 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 20 | 0.55 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 26 | 0.53 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 2 / 26 | 0.51 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 008 (11/12) a 031 (0/35)
2. Llevar **8 bicis** de 086 (13/17) a 010 (0/25)
3. Llevar **11 bicis** de 107-108 (37/55) a 116 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3195 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

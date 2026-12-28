# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 15:20 (hora de Ciudad de México).

## Último pronóstico: 28/12 15:20 a 16:20

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.1 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 0 / 16 | 0.99 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.95 | 11-18 |
| 041 Reforma - Av. de la Repúblic | 1 / 25 | 0.82 | 0.00 | 0-6 |
| 031 Hamburgo - Insurgentes | 32 / 33 | 0.00 | 0.76 | 25-33 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.67 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.64 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 2 / 25 | 0.61 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 17 / 19 | 0.00 | 0.59 | 11-19 |
| 263 Sadi Carnot - Gómez Farias | 1 / 29 | 0.57 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 031 (32/33) a 026 (0/14)
2. Llevar **9 bicis** de 260 (17/19) a 008 (0/16)
3. Llevar **8 bicis** de 118 (18/18) a 041 (1/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2962 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.180 | 0.107 |
| Persistencia | 0.169 | 0.091 |
| Persistencia 0/1 | 0.169 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

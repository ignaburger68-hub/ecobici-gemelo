# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 14:14 (hora de Ciudad de México).

## Último pronóstico: 14/12 14:14 a 15:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.1 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 0 / 24 | 0.98 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 28 | 0.98 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 0 / 30 | 0.97 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 30 / 32 | 0.00 | 0.91 | 28-32 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.91 | 10-17 |
| 116 Londres-Roma | 20 / 22 | 0.00 | 0.88 | 16-22 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.83 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 11 / 12 | 0.03 | 0.75 | 4-12 |
| 026 Reforma - Versalles | 1 / 11 | 0.71 | 0.06 | 0-8 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 029 (30/32) a 010 (0/24)
2. Llevar **13 bicis** de 116 (20/22) a 041 (0/28)
3. Llevar **9 bicis** de 118 (16/17) a 263 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1961 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

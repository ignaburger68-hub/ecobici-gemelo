# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 10:49 (hora de Ciudad de México).

## Último pronóstico: 08/12 10:49 a 11:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 20 / 20 | 0.00 | 0.99 | 16-20 |
| 031 Hamburgo - Insurgentes | 34 / 34 | 0.00 | 0.99 | 28-34 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.99 | 12-17 |
| 012 Río Lerma - Villalongín | 14 / 14 | 0.00 | 0.99 | 8-14 |
| 115 Roma-Dinamarca | 25 / 25 | 0.00 | 0.98 | 20-25 |
| 117 Londres-Nápoles | 31 / 31 | 0.00 | 0.98 | 25-31 |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 0.98 | 0.00 | 0-5 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 23 | 0.97 | 0.00 | 0-4 |
| 116 Londres-Roma | 20 / 21 | 0.00 | 0.95 | 18-21 |
| 008 Reforma - General Prim | 15 / 16 | 0.00 | 0.77 | 11-16 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 116 (20/21) a 256 (0/20)
2. Llevar **18 bicis** de 031 (34/34) a 041 (1/30)
3. Llevar **13 bicis** de 020 (20/20) a 259 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1530 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.045 |
| Sin resincronizar | 0.214 | 0.094 |
| Persistencia | 0.215 | 0.080 |
| Persistencia 0/1 | 0.215 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

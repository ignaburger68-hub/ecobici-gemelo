# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 09:20 (hora de Ciudad de México).

## Último pronóstico: 15/12 09:20 a 10:20

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 1.00 | 13-15 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 27 | 1.00 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.99 | 13-17 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.99 | 10-14 |
| 115 Roma-Dinamarca | 26 / 26 | 0.00 | 0.99 | 23-26 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 0 / 30 | 0.99 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 13 | 0.99 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 0 / 33 | 0.98 | 0.00 | 2-12 |
| 117 Londres-Nápoles | 25 / 30 | 0.00 | 0.95 | 28-30 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (25/30) a 270 (0/30)
2. Llevar **14 bicis** de 113 (15/15) a 256 (0/22)
3. Llevar **10 bicis** de 115 (26/26) a 086 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2011 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.199 | 0.101 |
| Persistencia | 0.199 | 0.090 |
| Persistencia 0/1 | 0.199 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

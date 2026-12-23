# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 09:10 (hora de Ciudad de México).

## Último pronóstico: 23/12 09:09 a 10:09

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.98 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 24 / 30 | 0.00 | 0.83 | 26-30 |
| 085 Rosas Moreno - Sullivan | 12 / 14 | 0.00 | 0.83 | 11-14 |
| 048 Independencia - Azueta | 6 / 11 | 0.01 | 0.36 | 5-11 |
| 259 Tómas Alva Edison-Ponciano A | 3 / 26 | 0.35 | 0.00 | 0-5 |
| 263 Sadi Carnot - Gómez Farias | 3 / 28 | 0.34 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 8 / 15 | 0.00 | 0.31 | 8-15 |
| 450 Ramos Arizpe- Av México Teno | 2 / 31 | 0.28 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 14 / 19 | 0.00 | 0.22 | 11-18 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 117 (24/30) a 086 (0/17)
2. Llevar **9 bicis** de 085 (12/14) a 256 (0/21)
3. Llevar **5 bicis** de 113 (8/15) a 259 (3/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2581 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.186 | 0.108 |
| Persistencia | 0.182 | 0.095 |
| Persistencia 0/1 | 0.182 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

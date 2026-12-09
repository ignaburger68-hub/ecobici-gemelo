# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 12:14 (hora de Ciudad de México).

## Último pronóstico: 09/12 12:14 a 13:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 1.00 | 0.00 | 0-2 |
| 256 Gómez Farías-Sadi Carnot | 0 / 20 | 0.99 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.99 | 8-13 |
| 450 Ramos Arizpe- Av México Teno | 0 / 28 | 0.97 | 0.00 | 0-4 |
| 119 Turín-Abraham González | 2 / 18 | 0.60 | 0.00 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 22 | 0.58 | 0.00 | 0-5 |
| 116 Londres-Roma | 13 / 18 | 0.00 | 0.51 | 11-18 |
| 026 Reforma - Versalles | 8 / 11 | 0.01 | 0.50 | 5-11 |
| 008 Reforma - General Prim | 3 / 15 | 0.43 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 14 / 17 | 0.02 | 0.34 | 5-15 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (13/13) a 256 (0/20)
2. Llevar **8 bicis** de 116 (13/18) a 263 (0/27)
3. Llevar **4 bicis** de 026 (8/11) a 450 (0/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1608 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.212 | 0.082 |
| Persistencia 0/1 | 0.212 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

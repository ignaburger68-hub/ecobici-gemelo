# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 07/12/2026 08:24 (hora de Ciudad de México).

## Último pronóstico: 07/12 08:24 a 09:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.8 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 18 | 1.00 | 0.00 | 0-2 |
| 117 Londres-Nápoles | 25 / 27 | 0.00 | 0.99 | 26-27 |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.99 | 14-18 |
| 113 General Prim-Versalles | 10 / 14 | 0.00 | 0.97 | 13-14 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.97 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 2 / 26 | 0.96 | 0.00 | 0-1 |
| 041 Reforma - Av. de la Repúblic | 1 / 26 | 0.87 | 0.00 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 6 / 24 | 0.87 | 0.00 | 0-2 |
| 255 José Rosas Moreno-Guillermo  | 3 / 28 | 0.86 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 20 / 22 | 0.00 | 0.83 | 12-22 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 117 (25/27) a 256 (0/18)
2. Llevar **10 bicis** de 113 (10/14) a 086 (1/16)
3. Llevar **15 bicis** de 118 (18/18) a 259 (6/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1448 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.217 | 0.096 |
| Persistencia | 0.219 | 0.079 |
| Persistencia 0/1 | 0.219 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

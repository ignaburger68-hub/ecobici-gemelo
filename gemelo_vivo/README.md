# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 16:05 (hora de Ciudad de México).

## Último pronóstico: 29/12 16:05 a 17:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.3 °C** · sin lluvia · viento 11 km/h · día hábil

El clima multiplica los **retiros por 0.80** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 0 / 23 | 1.00 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 0 / 14 | 0.99 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 2 / 28 | 0.87 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 1 / 23 | 0.86 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 16 | 0.84 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 2 / 28 | 0.83 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 3 / 19 | 0.80 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 5 / 33 | 0.79 | 0.00 | 0-7 |
| 255 José Rosas Moreno-Guillermo  | 1 / 34 | 0.77 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 117 (29/31) a 116 (0/23)
2. Llevar **14 bicis** de 003 (23/31) a 555 (5/33)
3. Llevar **12 bicis** de 031 (29/35) a 270 (2/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3037 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.177 | 0.107 |
| Persistencia | 0.167 | 0.090 |
| Persistencia 0/1 | 0.167 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

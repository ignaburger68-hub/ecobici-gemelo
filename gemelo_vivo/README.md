# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 07:48 (hora de Ciudad de México).

## Último pronóstico: 21/12 07:48 a 08:48

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 1.00 | 15-18 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 1.00 | 0.00 | 0-2 |
| 263 Sadi Carnot - Gómez Farias | 1 / 27 | 0.98 | 0.00 | 0-1 |
| 555 Ribera de San Cosme - Insurg | 1 / 31 | 0.96 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 1 / 13 | 0.93 | 0.01 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.80 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 3 / 14 | 0.78 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 9 / 15 | 0.00 | 0.72 | 11-15 |
| 255 José Rosas Moreno-Guillermo  | 4 / 33 | 0.68 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 3 / 19 | 0.64 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 118 (18/18) a 256 (0/22)
2. Llevar **9 bicis** de 113 (9/15) a 555 (1/31)
3. Llevar **11 bicis** de 116 (13/22) a 263 (1/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2433 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.108 |
| Persistencia | 0.187 | 0.097 |
| Persistencia 0/1 | 0.187 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

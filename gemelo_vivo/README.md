# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 09:22 (hora de Ciudad de México).

## Último pronóstico: 09/12 09:22 a 10:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.3 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 10 | 1.00 | 0.00 | 0-2 |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 1.00 | 0.00 | 0-1 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 22 | 1.00 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 0 / 28 | 1.00 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.99 | 9-13 |
| 020 Reforma- Río Támesis | 0 / 18 | 0.99 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 0 / 12 | 0.99 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.98 | 0.00 | 0-1 |
| 555 Ribera de San Cosme - Insurg | 2 / 31 | 0.94 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 2 / 28 | 0.92 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (13/13) a 086 (0/10)
2. Llevar **9 bicis** de 118 (12/16) a 555 (2/31)
3. Llevar **10 bicis** de 117 (17/28) a 256 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1596 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.046 |
| Sin resincronizar | 0.212 | 0.096 |
| Persistencia | 0.212 | 0.083 |
| Persistencia 0/1 | 0.212 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

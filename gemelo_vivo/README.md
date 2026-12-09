# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 09:36 (hora de Ciudad de México).

## Último pronóstico: 09/12 09:36 a 10:36

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 255 José Rosas Moreno-Guillermo  | 0 / 28 | 1.00 | 0.00 | 0-2 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.99 | 9-13 |
| 085 Rosas Moreno - Sullivan | 0 / 12 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 10 | 0.97 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 1 / 19 | 0.95 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 1 / 31 | 0.95 | 0.00 | 0-5 |
| 107-108 Tolsa-Balderas | 0 / 53 | 0.92 | 0.00 | 3-11 |
| 263 Sadi Carnot - Gómez Farias | 1 / 27 | 0.80 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 3 / 29 | 0.71 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (13/13) a 555 (1/31)
2. Llevar **9 bicis** de 118 (13/17) a 256 (1/19)
3. Llevar **8 bicis** de 117 (19/29) a 086 (1/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1597 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.046 |
| Sin resincronizar | 0.212 | 0.096 |
| Persistencia | 0.212 | 0.082 |
| Persistencia 0/1 | 0.212 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 07:34 (hora de Ciudad de México).

## Último pronóstico: 21/12 07:33 a 08:33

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
| 263 Sadi Carnot - Gómez Farias | 0 / 25 | 1.00 | 0.00 | 0-1 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 1.00 | 15-17 |
| 086 Sullivan-Insurgentes | 0 / 11 | 0.99 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.97 | 0.00 | 0-2 |
| 012 Río Lerma - Villalongín | 12 / 12 | 0.07 | 0.94 | 2-11 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.88 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 3 / 14 | 0.76 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 5 / 33 | 0.54 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 11 / 32 | 0.51 | 0.00 | 0-8 |
| 020 Reforma- Río Támesis | 4 / 19 | 0.45 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 118 (17/17) a 256 (1/22)
2. Llevar **18 bicis** de 098 (26/31) a 263 (0/25)
3. Llevar **9 bicis** de 107-108 (48/57) a 086 (0/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2432 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.187 | 0.097 |
| Persistencia 0/1 | 0.187 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

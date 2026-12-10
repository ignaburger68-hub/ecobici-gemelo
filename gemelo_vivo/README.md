# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 21:05 (hora de Ciudad de México).

## Último pronóstico: 09/12 21:05 a 22:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.2 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 1.00 | 8-10 |
| 555 Ribera de San Cosme - Insurg | 32 / 32 | 0.00 | 0.99 | 28-32 |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 0.99 | 28-33 |
| 115 Roma-Dinamarca | 0 / 23 | 0.98 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 13 / 13 | 0.02 | 0.97 | 6-13 |
| 260 Av. Juárez-Balderas | 17 / 18 | 0.00 | 0.88 | 15-18 |
| 008 Reforma - General Prim | 1 / 16 | 0.58 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 20 / 22 | 0.00 | 0.54 | 16-22 |
| 255 José Rosas Moreno-Guillermo  | 26 / 30 | 0.00 | 0.54 | 24-30 |
| 012 Río Lerma - Villalongín | 2 / 11 | 0.47 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (32/32) a 115 (0/23)
2. Llevar **17 bicis** de 029 (33/33) a 003 (4/28)
3. Llevar **10 bicis** de 260 (17/18) a 116 (4/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1645 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.211 | 0.083 |
| Persistencia 0/1 | 0.211 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

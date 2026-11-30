# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 15:14 (hora de Ciudad de México).

## Último pronóstico: 30/11 15:14 a 16:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.3 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 003 Reforma - Insurgentes | 1 / 29 | 0.89 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.89 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 3 / 26 | 0.85 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.81 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.77 | 0.00 | 0-8 |
| 098 Emilio Dondé-Av. Balderas | 2 / 31 | 0.68 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.68 | 0.00 | 0-8 |
| 255 José Rosas Moreno-Guillermo  | 1 / 33 | 0.66 | 0.00 | 1-8 |
| 112 Av. Morelos-Abraham González | 3 / 21 | 0.63 | 0.00 | 0-6 |
| 114 Lucerna-Abraham González | 19 / 21 | 0.00 | 0.60 | 15-21 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 114 (19/21) a 010 (3/26)
2. Llevar **15 bicis** de 107-108 (43/57) a 003 (1/29)
3. Llevar **10 bicis** de 107-108 (43/57) a 118 (2/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

976 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.058 |
| Persistencia 0/1 | 0.238 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

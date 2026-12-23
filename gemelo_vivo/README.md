# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 12:15 (hora de Ciudad de México).

## Último pronóstico: 23/12 12:14 a 13:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.9 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 0 / 21 | 1.00 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 0.99 | 0.00 | 0-2 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.85 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.84 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.64 | 9-15 |
| 086 Sullivan-Insurgentes | 4 / 17 | 0.60 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 3 / 29 | 0.45 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 27 / 29 | 0.00 | 0.33 | 19-28 |
| 270 De la República-Ponciano Arr | 4 / 31 | 0.32 | 0.00 | 0-8 |
| 260 Av. Juárez-Balderas | 5 / 21 | 0.30 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (13/15) a 256 (0/21)
2. Llevar **9 bicis** de 117 (27/29) a 085 (1/15)
3. Llevar **8 bicis** de 114 (17/22) a 012 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2594 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.049 |
| Sin resincronizar | 0.186 | 0.107 |
| Persistencia | 0.181 | 0.095 |
| Persistencia 0/1 | 0.181 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

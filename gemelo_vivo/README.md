# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 16:59 (hora de Ciudad de México).

## Último pronóstico: 22/12 16:59 a 17:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.6 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.87** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 22 | 0.98 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 9 / 9 | 0.05 | 0.97 | 3-9 |
| 086 Sullivan-Insurgentes | 15 / 16 | 0.00 | 0.97 | 10-16 |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 0.97 | 0.00 | 1-7 |
| 010 Reforma - Ramírez | 1 / 24 | 0.95 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 1 / 33 | 0.92 | 0.00 | 0-5 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.81 | 0.00 | 0-7 |
| 260 Av. Juárez-Balderas | 14 / 18 | 0.00 | 0.80 | 14-18 |
| 119 Turín-Abraham González | 25 / 27 | 0.00 | 0.61 | 19-27 |
| 115 Roma-Dinamarca | 6 / 21 | 0.59 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 086 (15/16) a 010 (1/24)
2. Llevar **11 bicis** de 260 (14/18) a 255 (1/33)
3. Llevar **12 bicis** de 119 (25/27) a 020 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2542 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.184 | 0.095 |
| Persistencia 0/1 | 0.184 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

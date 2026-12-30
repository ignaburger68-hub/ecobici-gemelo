# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 22:05 (hora de Ciudad de México).

## Último pronóstico: 29/12 22:05 a 23:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.6 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 0 / 31 | 0.99 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.67 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 13 / 15 | 0.00 | 0.59 | 8-15 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.46 | 0.00 | 0-3 |
| 029 Reforma - Bucareli | 28 / 32 | 0.00 | 0.34 | 26-32 |
| 048 Independencia - Azueta | 3 / 10 | 0.18 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 5 / 25 | 0.16 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 17 / 21 | 0.00 | 0.14 | 13-20 |
| 256 Gómez Farías-Sadi Carnot | 16 / 22 | 0.00 | 0.05 | 13-19 |
| 450 Ramos Arizpe- Av México Teno | 20 / 30 | 0.00 | 0.03 | 19-26 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 086 (13/15) a 270 (0/31)
2. Llevar **11 bicis** de 029 (28/32) a 114 (1/23)
3. Llevar **7 bicis** de 260 (17/21) a 012 (2/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3062 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.176 | 0.107 |
| Persistencia | 0.166 | 0.090 |
| Persistencia 0/1 | 0.166 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

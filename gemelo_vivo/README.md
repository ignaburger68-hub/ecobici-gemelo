# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 15:26 (hora de Ciudad de México).

## Último pronóstico: 11/12 15:26 a 16:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.8 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.77** y las **devoluciones por 0.81** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 15 | 0.98 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.96 | 13-21 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.83 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 2 / 15 | 0.72 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 7 / 31 | 0.65 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 2 / 22 | 0.64 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 3 / 12 | 0.50 | 0.05 | 0-8 |
| 008 Reforma - General Prim | 3 / 13 | 0.48 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 3 / 28 | 0.47 | 0.00 | 0-9 |
| 048 Independencia - Azueta | 5 / 9 | 0.14 | 0.43 | 1-8 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (21/21) a 270 (7/31)
2. Llevar **8 bicis** de 098 (26/30) a 085 (0/15)
3. Llevar **9 bicis** de 112 (17/23) a 256 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1764 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.204 | 0.096 |
| Persistencia | 0.202 | 0.087 |
| Persistencia 0/1 | 0.202 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

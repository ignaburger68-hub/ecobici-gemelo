# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 03:03 (hora de Ciudad de México).

## Último pronóstico: 29/12 22:48 a 23:48

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.7 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 0.98 | 27-30 |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 0.97 | 10-15 |
| 270 De la República-Ponciano Arr | 2 / 31 | 0.52 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 3 / 23 | 0.35 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.29 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 3 / 26 | 0.29 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 3 / 10 | 0.24 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 29 / 32 | 0.00 | 0.20 | 26-32 |
| 112 Av. Morelos-Abraham González | 16 / 21 | 0.00 | 0.02 | 14-19 |
| 003 Reforma - Insurgentes | 23 / 29 | 0.00 | 0.01 | 21-26 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 086 (15/15) a 270 (2/31)
2. Llevar **11 bicis** de 450 (30/30) a 114 (3/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3069 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

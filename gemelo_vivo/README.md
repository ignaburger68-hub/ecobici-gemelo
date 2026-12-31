# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 07:32 (hora de Ciudad de México).

## Último pronóstico: 31/12 07:32 a 08:32

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.9 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.50 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 9 / 11 | 0.01 | 0.36 | 5-11 |
| 041 Reforma - Av. de la Repúblic | 4 / 27 | 0.31 | 0.00 | 0-7 |
| 270 De la República-Ponciano Arr | 5 / 31 | 0.27 | 0.00 | 0-7 |
| 003 Reforma - Insurgentes | 25 / 27 | 0.00 | 0.27 | 21-26 |
| 010 Reforma - Ramírez | 3 / 25 | 0.24 | 0.00 | 1-8 |
| 086 Sullivan-Insurgentes | 6 / 17 | 0.15 | 0.00 | 1-8 |
| 116 Londres-Roma | 4 / 21 | 0.06 | 0.00 | 2-9 |
| 008 Reforma - General Prim | 9 / 14 | 0.00 | 0.04 | 7-12 |

### Plan recomendado del camión

1. Llevar **4 bicis** de 085 (9/11) a 114 (0/23)
2. Llevar **7 bicis** de 003 (25/27) a 112 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3143 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.163 | 0.090 |
| Persistencia 0/1 | 0.163 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

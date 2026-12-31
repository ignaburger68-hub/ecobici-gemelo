# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 08:14 (hora de Ciudad de México).

## Último pronóstico: 31/12 08:14 a 09:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.9 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 11 | 0.99 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.48 | 0.00 | 1-7 |
| 270 De la República-Ponciano Arr | 4 / 31 | 0.33 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 3 / 20 | 0.28 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 25 / 27 | 0.00 | 0.18 | 21-26 |
| 555 Ribera de San Cosme - Insurg | 7 / 33 | 0.17 | 0.00 | 1-9 |
| 116 Londres-Roma | 3 / 21 | 0.15 | 0.00 | 1-8 |
| 041 Reforma - Av. de la Repúblic | 6 / 27 | 0.12 | 0.00 | 1-8 |
| 085 Rosas Moreno - Sullivan | 7 / 11 | 0.03 | 0.12 | 3-10 |
| 008 Reforma - General Prim | 10 / 14 | 0.00 | 0.10 | 8-13 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 003 (25/27) a 048 (0/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3146 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.084 | 0.047 |
| Sin resincronizar | 0.173 | 0.107 |
| Persistencia | 0.162 | 0.090 |
| Persistencia 0/1 | 0.162 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

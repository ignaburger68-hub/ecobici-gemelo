# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 08:29 (hora de Ciudad de México).

## Último pronóstico: 31/12 08:29 a 09:29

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
| 048 Independencia - Azueta | 0 / 11 | 0.98 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.41 | 0.00 | 1-8 |
| 116 Londres-Roma | 2 / 21 | 0.30 | 0.00 | 1-8 |
| 112 Av. Morelos-Abraham González | 3 / 23 | 0.20 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 5 / 27 | 0.19 | 0.00 | 1-8 |
| 003 Reforma - Insurgentes | 23 / 26 | 0.00 | 0.16 | 19-25 |
| 260 Av. Juárez-Balderas | 4 / 20 | 0.14 | 0.00 | 1-7 |
| 270 De la República-Ponciano Arr | 5 / 31 | 0.14 | 0.00 | 1-8 |
| 555 Ribera de San Cosme - Insurg | 7 / 34 | 0.13 | 0.00 | 1-10 |
| 085 Rosas Moreno - Sullivan | 5 / 10 | 0.06 | 0.12 | 2-9 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 003 (23/26) a 048 (0/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3147 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

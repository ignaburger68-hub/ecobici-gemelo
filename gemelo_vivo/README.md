# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 31/12/2026 08:57 (hora de Ciudad de México).

## Último pronóstico: 31/12 08:57 a 09:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 1 / 11 | 0.63 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 2 / 19 | 0.55 | 0.00 | 0-5 |
| 555 Ribera de San Cosme - Insurg | 4 / 34 | 0.41 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 4 / 17 | 0.39 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 3 / 27 | 0.31 | 0.00 | 1-7 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.21 | 0.00 | 1-9 |
| 116 Londres-Roma | 4 / 21 | 0.17 | 0.00 | 1-8 |
| 085 Rosas Moreno - Sullivan | 6 / 10 | 0.02 | 0.12 | 3-9 |
| 008 Reforma - General Prim | 10 / 14 | 0.00 | 0.11 | 7-13 |
| 115 Roma-Dinamarca | 17 / 24 | 0.00 | 0.11 | 15-22 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 115 (17/24) a 555 (4/34)
2. Llevar **4 bicis** de 113 (7/14) a 260 (2/19)
3. Llevar **4 bicis** de 008 (10/14) a 048 (1/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3149 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 07:13 (hora de Ciudad de México).

## Último pronóstico: 28/12 07:13 a 08:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**6.2 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 116 Londres-Roma | 0 / 22 | 0.97 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.93 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 12 / 13 | 0.00 | 0.80 | 10-13 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.67 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 1 / 24 | 0.63 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 3 / 19 | 0.60 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 22 / 23 | 0.00 | 0.58 | 17-22 |
| 085 Rosas Moreno - Sullivan | 3 / 10 | 0.56 | 0.01 | 0-4 |
| 008 Reforma - General Prim | 1 / 16 | 0.45 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 7 / 15 | 0.42 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 026 (12/13) a 256 (1/21)
2. Llevar **10 bicis** de 112 (22/23) a 041 (3/19)
3. Llevar **8 bicis** de 098 (29/31) a 116 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2928 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 28/12/2026 07:27 (hora de Ciudad de México).

## Último pronóstico: 28/12 07:27 a 08:27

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
| 116 Londres-Roma | 0 / 22 | 0.98 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 23 / 23 | 0.00 | 0.98 | 18-23 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.95 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 4 / 24 | 0.71 | 0.00 | 0-5 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.70 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 3 / 10 | 0.70 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 3 / 19 | 0.63 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 16 | 0.52 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 11 / 13 | 0.00 | 0.45 | 9-13 |
| 115 Roma-Dinamarca | 2 / 24 | 0.44 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 112 (23/23) a 256 (1/21)
2. Llevar **7 bicis** de 026 (11/13) a 010 (4/24)
3. Llevar **9 bicis** de 098 (29/31) a 116 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2929 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

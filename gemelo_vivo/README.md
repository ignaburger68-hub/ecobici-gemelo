# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/11/2026 18:18 (hora de Ciudad de México).

## Último pronóstico: 30/11 18:18 a 19:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.97 | 0.00 | 2-13 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.97 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 1 / 17 | 0.97 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.96 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 1 / 31 | 0.93 | 0.00 | 0-8 |
| 026 Reforma - Versalles | 11 / 11 | 0.03 | 0.92 | 4-11 |
| 113 General Prim-Versalles | 3 / 13 | 0.87 | 0.00 | 0-2 |
| 008 Reforma - General Prim | 5 / 16 | 0.86 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.84 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 3 / 22 | 0.78 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 555 (18/34) a 012 (1/14)
2. Llevar **9 bicis** de 116 (18/21) a 008 (5/16)
3. Llevar **11 bicis** de 107-108 (47/56) a 118 (1/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

989 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.111 | 0.035 |
| Sin resincronizar | 0.237 | 0.082 |
| Persistencia | 0.239 | 0.058 |
| Persistencia 0/1 | 0.239 | 0.058 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

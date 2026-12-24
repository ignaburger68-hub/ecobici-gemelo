# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 24/12/2026 17:47 (hora de Ciudad de México).

## Último pronóstico: 24/12 17:47 a 18:47

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.9 °C** · sin lluvia · viento 10 km/h · día hábil

El clima multiplica los **retiros por 0.71** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más frío (< −3 °C) | 0.840 | 0.889 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 14 | 0.98 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.98 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.87 | 10-15 |
| 020 Reforma- Río Támesis | 1 / 22 | 0.79 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 1 / 28 | 0.55 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 3 / 23 | 0.44 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 3 / 24 | 0.36 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.31 | 8-15 |
| 008 Reforma - General Prim | 4 / 17 | 0.17 | 0.00 | 1-7 |
| 116 Londres-Roma | 5 / 23 | 0.14 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 086 (14/15) a 026 (0/14)
2. Llevar **8 bicis** de 555 (17/34) a 085 (0/13)
3. Llevar **10 bicis** de 270 (18/32) a 020 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2688 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.183 | 0.108 |
| Persistencia | 0.177 | 0.095 |
| Persistencia 0/1 | 0.177 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

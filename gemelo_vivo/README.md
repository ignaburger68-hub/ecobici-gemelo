# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 20:11 (hora de Ciudad de México).

## Último pronóstico: 20/12 20:11 a 21:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.9 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 112 Av. Morelos-Abraham González | 0 / 20 | 0.98 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.82 | 26-33 |
| 026 Reforma - Versalles | 13 / 15 | 0.00 | 0.67 | 10-15 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.65 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 24 / 29 | 0.00 | 0.45 | 19-29 |
| 117 Londres-Nápoles | 28 / 30 | 0.00 | 0.36 | 25-30 |
| 256 Gómez Farías-Sadi Carnot | 2 / 22 | 0.29 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 2 / 14 | 0.28 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 13 / 18 | 0.00 | 0.26 | 9-18 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 029 (32/33) a 112 (0/20)
2. Llevar **6 bicis** de 026 (13/15) a 012 (1/12)
3. Llevar **9 bicis** de 041 (24/29) a 115 (5/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2414 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

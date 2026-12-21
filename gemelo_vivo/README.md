# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 19:57 (hora de Ciudad de México).

## Último pronóstico: 20/12 19:57 a 20:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.9 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.96** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.97 | 14-17 |
| 112 Av. Morelos-Abraham González | 0 / 19 | 0.96 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 14 / 15 | 0.00 | 0.91 | 11-15 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.84 | 27-33 |
| 256 Gómez Farías-Sadi Carnot | 1 / 22 | 0.69 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.65 | 0.00 | 0-5 |
| 255 José Rosas Moreno-Guillermo  | 1 / 32 | 0.50 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 23 / 29 | 0.00 | 0.50 | 19-29 |
| 020 Reforma- Río Támesis | 14 / 18 | 0.00 | 0.46 | 10-18 |
| 260 Av. Juárez-Balderas | 13 / 18 | 0.00 | 0.44 | 10-18 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 029 (32/33) a 112 (0/19)
2. Llevar **8 bicis** de 026 (14/15) a 256 (1/22)
3. Llevar **12 bicis** de 041 (23/29) a 255 (1/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2413 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

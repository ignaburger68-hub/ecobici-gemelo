# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 09:54 (hora de Ciudad de México).

## Último pronóstico: 10/12 09:54 a 10:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 1.00 | 12-14 |
| 117 Londres-Nápoles | 29 / 29 | 0.00 | 1.00 | 26-29 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 1.00 | 16-19 |
| 114 Lucerna-Abraham González | 23 / 23 | 0.00 | 1.00 | 21-23 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 1.00 | 11-14 |
| 086 Sullivan-Insurgentes | 0 / 13 | 0.98 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 25 / 26 | 0.00 | 0.92 | 23-26 |
| 119 Turín-Abraham González | 0 / 15 | 0.90 | 0.10 | 4-14 |
| 256 Gómez Farías-Sadi Carnot | 1 / 20 | 0.87 | 0.00 | 0-4 |
| 116 Londres-Roma | 0 / 8 | 0.86 | 0.75 | 5-8 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 117 (29/29) a 256 (1/20)
2. Llevar **19 bicis** de 114 (23/23) a 041 (2/31)
3. Llevar **10 bicis** de 113 (14/14) a 086 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1670 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.211 | 0.095 |
| Persistencia | 0.209 | 0.083 |
| Persistencia 0/1 | 0.209 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

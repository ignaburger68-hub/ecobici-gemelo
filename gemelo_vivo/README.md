# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 22:05 (hora de Ciudad de México).

## Último pronóstico: 30/12 22:04 a 23:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.9 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.98 | 11-15 |
| 116 Londres-Roma | 20 / 21 | 0.00 | 0.74 | 17-21 |
| 256 Gómez Farías-Sadi Carnot | 21 / 22 | 0.00 | 0.69 | 18-22 |
| 086 Sullivan-Insurgentes | 15 / 17 | 0.00 | 0.65 | 11-17 |
| 010 Reforma - Ramírez | 2 / 26 | 0.59 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.50 | 10-14 |
| 085 Rosas Moreno - Sullivan | 1 / 11 | 0.48 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 26 / 28 | 0.00 | 0.41 | 23-28 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.40 | 15-19 |
| 026 Reforma - Versalles | 3 / 14 | 0.38 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 086 (15/17) a 010 (2/26)
2. Llevar **14 bicis** de 116 (20/21) a 031 (5/36)
3. Llevar **7 bicis** de 256 (21/22) a 026 (3/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3133 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.085 | 0.047 |
| Sin resincronizar | 0.174 | 0.107 |
| Persistencia | 0.163 | 0.090 |
| Persistencia 0/1 | 0.163 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

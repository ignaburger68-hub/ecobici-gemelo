# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 06:02 (hora de Ciudad de México).

## Último pronóstico: 23/12 06:02 a 07:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-2 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.99 | 15-21 |
| 116 Londres-Roma | 0 / 21 | 0.98 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 34 / 34 | 0.00 | 0.98 | 30-34 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.98 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 1 / 14 | 0.52 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 1 / 14 | 0.17 | 0.00 | 1-6 |
| 086 Sullivan-Insurgentes | 14 / 17 | 0.00 | 0.16 | 8-16 |
| 085 Rosas Moreno - Sullivan | 9 / 13 | 0.00 | 0.12 | 7-12 |
| 115 Roma-Dinamarca | 2 / 25 | 0.08 | 0.00 | 1-6 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 260 (21/21) a 116 (0/21)
2. Llevar **6 bicis** de 255 (34/34) a 008 (0/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2571 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.187 | 0.108 |
| Persistencia | 0.183 | 0.096 |
| Persistencia 0/1 | 0.183 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

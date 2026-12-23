# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 00:50 (hora de Ciudad de México).

## Último pronóstico: 22/12 22:57 a 23:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.98 | 17-21 |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 0.98 | 25-32 |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 0.98 | 13-17 |
| 116 Londres-Roma | 21 / 21 | 0.00 | 0.96 | 17-21 |
| 008 Reforma - General Prim | 1 / 16 | 0.70 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 1 / 15 | 0.70 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.56 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 32 / 34 | 0.00 | 0.54 | 30-34 |
| 114 Lucerna-Abraham González | 2 / 22 | 0.53 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 2 / 25 | 0.45 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 086 (17/17) a 026 (1/15)
2. Llevar **9 bicis** de 029 (32/32) a 008 (1/16)
3. Llevar **10 bicis** de 260 (21/21) a 114 (2/22)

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

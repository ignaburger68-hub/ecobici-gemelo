# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 21:44 (hora de Ciudad de México).

## Último pronóstico: 22/12 21:44 a 22:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.1 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 1.00 | 8-11 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.99 | 17-21 |
| 115 Roma-Dinamarca | 2 / 25 | 0.79 | 0.00 | 0-3 |
| 116 Londres-Roma | 21 / 22 | 0.00 | 0.72 | 17-22 |
| 086 Sullivan-Insurgentes | 15 / 17 | 0.00 | 0.64 | 10-17 |
| 026 Reforma - Versalles | 2 / 15 | 0.54 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.46 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 2 / 19 | 0.46 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 2 / 17 | 0.33 | 0.00 | 1-6 |
| 555 Ribera de San Cosme - Insurg | 27 / 35 | 0.00 | 0.22 | 24-35 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 048 (11/11) a 115 (2/25)
2. Llevar **9 bicis** de 260 (21/21) a 026 (2/15)
3. Llevar **7 bicis** de 086 (15/17) a 118 (2/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2562 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

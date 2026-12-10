# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 22:46 (hora de Ciudad de México).

## Último pronóstico: 09/12 22:46 a 23:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.8 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 15 | 1.00 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 0 / 18 | 1.00 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 0 / 21 | 0.99 | 0.00 | 0-2 |
| 008 Reforma - General Prim | 0 / 16 | 0.99 | 0.00 | 0-2 |
| 260 Av. Juárez-Balderas | 17 / 17 | 0.00 | 0.96 | 13-17 |
| 555 Ribera de San Cosme - Insurg | 31 / 32 | 0.00 | 0.83 | 25-32 |
| 117 Londres-Nápoles | 1 / 29 | 0.83 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 1 / 23 | 0.82 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 12 / 13 | 0.00 | 0.79 | 8-13 |
| 012 Río Lerma - Villalongín | 1 / 11 | 0.74 | 0.00 | 0-2 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (31/32) a 010 (0/21)
2. Llevar **7 bicis** de 086 (12/13) a 026 (0/15)
3. Llevar **8 bicis** de 260 (17/17) a 008 (0/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1652 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.212 | 0.095 |
| Persistencia | 0.211 | 0.083 |
| Persistencia 0/1 | 0.211 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

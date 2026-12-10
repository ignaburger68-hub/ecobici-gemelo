# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 01:07 (hora de Ciudad de México).

## Último pronóstico: 09/12 23:00 a 00:00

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
| 008 Reforma - General Prim | 0 / 16 | 1.00 | 0.00 | 0-2 |
| 260 Av. Juárez-Balderas | 17 / 17 | 0.00 | 0.98 | 13-17 |
| 115 Roma-Dinamarca | 1 / 23 | 0.76 | 0.00 | 0-2 |
| 117 Londres-Nápoles | 1 / 29 | 0.71 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 1 / 15 | 0.70 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 31 / 32 | 0.00 | 0.67 | 25-32 |
| 010 Reforma - Ramírez | 1 / 21 | 0.67 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 11 / 13 | 0.00 | 0.61 | 9-13 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.60 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 2 / 19 | 0.57 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 260 (17/17) a 008 (0/16)
2. Llevar **6 bicis** de 086 (11/13) a 115 (1/23)
3. Llevar **12 bicis** de 555 (31/32) a 020 (2/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1657 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.212 | 0.095 |
| Persistencia | 0.210 | 0.083 |
| Persistencia 0/1 | 0.210 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

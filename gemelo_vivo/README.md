# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 07:05 (hora de Ciudad de México).

## Último pronóstico: 14/12 07:05 a 08:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.0 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 12-15 |
| 008 Reforma - General Prim | 0 / 17 | 0.98 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.97 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 2 / 23 | 0.96 | 0.00 | 0-2 |
| 115 Roma-Dinamarca | 0 / 25 | 0.96 | 0.00 | 1-8 |
| 270 De la República-Ponciano Arr | 2 / 32 | 0.80 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 4 / 24 | 0.79 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 9 / 18 | 0.68 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 6 / 18 | 0.64 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 3 / 8 | 0.58 | 0.02 | 0-4 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 113 (15/15) a 086 (1/15)
2. Llevar **13 bicis** de 029 (22/27) a 041 (2/23)
3. Llevar **12 bicis** de 119 (23/25) a 010 (4/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1931 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

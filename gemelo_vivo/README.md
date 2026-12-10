# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 18:28 (hora de Ciudad de México).

## Último pronóstico: 09/12 18:28 a 19:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.1 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 14 | 1.00 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 15-19 |
| 031 Hamburgo - Insurgentes | 1 / 27 | 0.99 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 1 / 16 | 0.98 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 0 / 28 | 0.98 | 0.00 | 0-7 |
| 117 Londres-Nápoles | 1 / 28 | 0.98 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 2 / 9 | 0.97 | 0.02 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.97 | 0.00 | 0-9 |
| 020 Reforma- Río Támesis | 3 / 19 | 0.88 | 0.00 | 0-4 |
| 270 De la República-Ponciano Arr | 1 / 27 | 0.79 | 0.00 | 2-12 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 260 (19/19) a 031 (1/27)
2. Llevar **13 bicis** de 555 (14/31) a 115 (1/16)
3. Llevar **19 bicis** de 107-108 (33/55) a 117 (1/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1634 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.211 | 0.082 |
| Persistencia 0/1 | 0.211 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

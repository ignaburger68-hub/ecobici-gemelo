# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 21:34 (hora de Ciudad de México).

## Último pronóstico: 09/12 21:34 a 22:34

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.4 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 0.99 | 13-18 |
| 555 Ribera de San Cosme - Insurg | 32 / 32 | 0.00 | 0.99 | 29-32 |
| 020 Reforma- Río Támesis | 0 / 19 | 0.98 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 13 / 13 | 0.01 | 0.98 | 9-13 |
| 115 Roma-Dinamarca | 0 / 23 | 0.98 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 20 / 21 | 0.00 | 0.89 | 17-21 |
| 012 Río Lerma - Villalongín | 1 / 11 | 0.73 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.68 | 27-33 |
| 008 Reforma - General Prim | 1 / 16 | 0.55 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 3 / 18 | 0.47 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 555 (32/32) a 115 (0/23)
2. Llevar **9 bicis** de 086 (13/13) a 020 (0/19)
3. Llevar **11 bicis** de 260 (18/18) a 118 (3/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1647 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.211 | 0.083 |
| Persistencia 0/1 | 0.211 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

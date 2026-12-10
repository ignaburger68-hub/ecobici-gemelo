# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 22:02 (hora de Ciudad de México).

## Último pronóstico: 09/12 22:02 a 23:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.4 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 23 | 0.99 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.89 | 0.00 | 0-2 |
| 026 Reforma - Versalles | 2 / 15 | 0.82 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 30 / 32 | 0.00 | 0.78 | 26-32 |
| 012 Río Lerma - Villalongín | 1 / 11 | 0.75 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 1 / 16 | 0.68 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 2 / 19 | 0.67 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 3 / 22 | 0.66 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 11 / 13 | 0.02 | 0.65 | 5-13 |
| 255 José Rosas Moreno-Guillermo  | 27 / 29 | 0.00 | 0.63 | 25-29 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 555 (30/32) a 115 (0/23)
2. Llevar **13 bicis** de 255 (27/29) a 118 (1/18)
3. Llevar **6 bicis** de 086 (11/13) a 026 (2/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1649 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.101 | 0.045 |
| Sin resincronizar | 0.212 | 0.095 |
| Persistencia | 0.211 | 0.083 |
| Persistencia 0/1 | 0.211 | 0.083 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

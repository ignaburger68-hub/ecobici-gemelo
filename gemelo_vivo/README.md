# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 06:19 (hora de Ciudad de México).

## Último pronóstico: 10/12 06:19 a 07:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.9 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.89** y las **devoluciones por 0.90** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | mucho más cálido (> 3 °C) | 0.925 | 0.927 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 16 | 1.00 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.99 | 0.00 | 0-3 |
| 116 Londres-Roma | 0 / 8 | 0.98 | 0.04 | 1-6 |
| 263 Sadi Carnot - Gómez Farias | 29 / 29 | 0.00 | 0.98 | 25-29 |
| 119 Turín-Abraham González | 0 / 15 | 0.98 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.97 | 0.00 | 1-10 |
| 012 Río Lerma - Villalongín | 10 / 11 | 0.00 | 0.74 | 8-11 |
| 085 Rosas Moreno - Sullivan | 12 / 13 | 0.00 | 0.73 | 9-13 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.72 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 1 / 15 | 0.65 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 085 (12/13) a 041 (0/29)
2. Llevar **6 bicis** de 012 (10/11) a 008 (0/16)
3. Llevar **8 bicis** de 263 (29/29) a 020 (1/19)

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

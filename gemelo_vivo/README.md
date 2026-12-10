# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 10/12/2026 06:05 (hora de Ciudad de México).

## Último pronóstico: 10/12 06:05 a 07:05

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
| 008 Reforma - General Prim | 0 / 15 | 1.00 | 0.00 | 0-2 |
| 119 Turín-Abraham González | 0 / 15 | 0.99 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 19 | 0.99 | 0.00 | 0-2 |
| 116 Londres-Roma | 0 / 8 | 0.99 | 0.00 | 0-4 |
| 263 Sadi Carnot - Gómez Farias | 29 / 29 | 0.00 | 0.98 | 26-29 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.72 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 12 / 13 | 0.00 | 0.67 | 10-13 |
| 113 General Prim-Versalles | 1 / 15 | 0.56 | 0.00 | 0-2 |
| 003 Reforma - Insurgentes | 1 / 28 | 0.49 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 1 / 29 | 0.44 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 085 (12/13) a 020 (0/19)
2. Llevar **7 bicis** de 263 (29/29) a 008 (0/15)
3. Llevar **7 bicis** de 256 (19/21) a 041 (1/29)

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

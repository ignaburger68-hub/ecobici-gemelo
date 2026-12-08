# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 08/12/2026 08:39 (hora de Ciudad de México).

## Último pronóstico: 08/12 08:39 a 09:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 26 / 30 | 0.00 | 1.00 | 27-30 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 1.00 | 17-19 |
| 026 Reforma - Versalles | 15 / 15 | 0.00 | 1.00 | 13-15 |
| 113 General Prim-Versalles | 10 / 14 | 0.00 | 0.99 | 13-14 |
| 012 Río Lerma - Villalongín | 15 / 15 | 0.00 | 0.98 | 12-15 |
| 115 Roma-Dinamarca | 22 / 26 | 0.00 | 0.97 | 24-26 |
| 020 Reforma- Río Támesis | 20 / 22 | 0.00 | 0.86 | 17-22 |
| 114 Lucerna-Abraham González | 12 / 23 | 0.00 | 0.83 | 21-23 |
| 256 Gómez Farías-Sadi Carnot | 3 / 20 | 0.81 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 17 / 26 | 0.00 | 0.76 | 21-26 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 117 (26/30) a 256 (3/20)
2. Llevar **17 bicis** de 115 (22/26) a 555 (1/28)
3. Llevar **17 bicis** de 118 (19/19) a 003 (5/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1521 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.044 |
| Sin resincronizar | 0.214 | 0.093 |
| Persistencia | 0.215 | 0.079 |
| Persistencia 0/1 | 0.215 | 0.079 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 08:56 (hora de Ciudad de México).

## Último pronóstico: 18/12 08:56 a 09:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.99 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 0 / 23 | 0.99 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 0 / 12 | 0.99 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.95 | 12-15 |
| 114 Lucerna-Abraham González | 18 / 23 | 0.00 | 0.83 | 20-23 |
| 020 Reforma- Río Támesis | 2 / 19 | 0.80 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 3 / 11 | 0.72 | 0.01 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 8 / 33 | 0.66 | 0.00 | 2-12 |
| 012 Río Lerma - Villalongín | 2 / 14 | 0.61 | 0.01 | 0-8 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 114 (18/23) a 041 (0/30)
2. Llevar **11 bicis** de 113 (14/15) a 086 (0/16)
3. Llevar **9 bicis** de 118 (15/19) a 256 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2224 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.194 | 0.106 |
| Persistencia | 0.191 | 0.096 |
| Persistencia 0/1 | 0.191 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

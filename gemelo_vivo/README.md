# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 08:13 (hora de Ciudad de México).

## Último pronóstico: 18/12 08:13 a 09:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.8 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 11 | 1.00 | 0.00 | 0-2 |
| 012 Río Lerma - Villalongín | 0 / 12 | 0.99 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 7 / 22 | 0.84 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 4 / 16 | 0.84 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 6 / 22 | 0.75 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 7 / 32 | 0.65 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 7 / 15 | 0.61 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 10 / 15 | 0.00 | 0.61 | 10-15 |
| 555 Ribera de San Cosme - Insurg | 13 / 34 | 0.59 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 4 / 22 | 0.40 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (10/15) a 012 (0/12)
2. Llevar **9 bicis** de 114 (15/23) a 048 (0/11)
3. Llevar **12 bicis** de 098 (17/26) a 256 (7/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2221 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.094 | 0.050 |
| Sin resincronizar | 0.194 | 0.106 |
| Persistencia | 0.191 | 0.096 |
| Persistencia 0/1 | 0.191 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

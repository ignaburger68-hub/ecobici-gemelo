# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 30/12/2026 08:16 (hora de Ciudad de México).

## Último pronóstico: 30/12 08:16 a 09:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**10.7 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 13 / 13 | 0.00 | 0.99 | 9-13 |
| 026 Reforma - Versalles | 12 / 14 | 0.00 | 0.83 | 10-14 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.68 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 2 / 28 | 0.63 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 1 / 21 | 0.61 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 1 / 10 | 0.56 | 0.01 | 0-6 |
| 113 General Prim-Versalles | 9 / 15 | 0.00 | 0.34 | 9-15 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.33 | 0.00 | 2-11 |
| 012 Río Lerma - Villalongín | 4 / 13 | 0.23 | 0.01 | 1-8 |
| 112 Av. Morelos-Abraham González | 3 / 20 | 0.20 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 085 (13/13) a 086 (2/15)
2. Llevar **9 bicis** de 026 (12/14) a 119 (2/28)
3. Llevar **5 bicis** de 113 (9/15) a 020 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3075 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.176 | 0.107 |
| Persistencia | 0.165 | 0.090 |
| Persistencia 0/1 | 0.165 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

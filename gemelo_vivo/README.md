# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 08:52 (hora de Ciudad de México).

## Último pronóstico: 17/12 08:52 a 09:52

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.8 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.99 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.99 | 14-19 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.99 | 12-14 |
| 117 Londres-Nápoles | 26 / 30 | 0.00 | 0.97 | 28-30 |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.86 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 28 | 0.84 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.82 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 15 / 22 | 0.00 | 0.80 | 18-22 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.72 | 0.01 | 1-10 |
| 020 Reforma- Río Támesis | 2 / 22 | 0.69 | 0.00 | 1-10 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 117 (26/30) a 041 (2/28)
2. Llevar **11 bicis** de 113 (13/14) a 086 (0/15)
3. Llevar **12 bicis** de 114 (15/22) a 256 (1/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2152 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.198 | 0.104 |
| Persistencia | 0.195 | 0.095 |
| Persistencia 0/1 | 0.195 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

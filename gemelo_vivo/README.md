# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 08:10 (hora de Ciudad de México).

## Último pronóstico: 17/12 08:10 a 09:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.3 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 1.00 | 13-15 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.99 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.98 | 15-19 |
| 048 Independencia - Azueta | 11 / 11 | 0.05 | 0.95 | 2-10 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.94 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 3 / 15 | 0.91 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 24 / 31 | 0.00 | 0.79 | 24-31 |
| 555 Ribera de San Cosme - Insurg | 11 / 34 | 0.63 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 10 / 22 | 0.54 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 2 / 27 | 0.49 | 0.00 | 1-14 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 113 (15/15) a 086 (1/16)
2. Llevar **11 bicis** de 118 (18/19) a 085 (3/15)
3. Llevar **11 bicis** de 117 (24/31) a 012 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2149 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

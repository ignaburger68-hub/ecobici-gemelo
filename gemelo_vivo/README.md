# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 07:27 (hora de Ciudad de México).

## Último pronóstico: 17/12 07:27 a 08:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.7 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 1.00 | 5-10 |
| 008 Reforma - General Prim | 0 / 16 | 0.96 | 0.00 | 1-9 |
| 086 Sullivan-Insurgentes | 2 / 14 | 0.63 | 0.03 | 0-9 |
| 118 Liverpool-Dinamarca | 9 / 19 | 0.00 | 0.58 | 14-19 |
| 012 Río Lerma - Villalongín | 2 / 13 | 0.56 | 0.02 | 0-7 |
| 113 General Prim-Versalles | 8 / 15 | 0.00 | 0.50 | 10-15 |
| 270 De la República-Ponciano Arr | 30 / 33 | 0.00 | 0.33 | 21-31 |
| 020 Reforma- Río Támesis | 12 / 23 | 0.00 | 0.28 | 12-23 |
| 555 Ribera de San Cosme - Insurg | 18 / 35 | 0.15 | 0.00 | 0-16 |
| 026 Reforma - Versalles | 3 / 15 | 0.13 | 0.04 | 3-12 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 048 (10/10) a 086 (2/14)
2. Llevar **6 bicis** de 118 (9/19) a 012 (2/13)
3. Llevar **6 bicis** de 113 (8/15) a 008 (0/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2146 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

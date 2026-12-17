# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 07:41 (hora de Ciudad de México).

## Último pronóstico: 17/12 07:41 a 08:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.7 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 2 / 13 | 0.88 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 2 / 13 | 0.82 | 0.02 | 0-7 |
| 113 General Prim-Versalles | 8 / 14 | 0.00 | 0.71 | 10-14 |
| 048 Independencia - Azueta | 9 / 10 | 0.04 | 0.67 | 3-10 |
| 118 Liverpool-Dinamarca | 10 / 19 | 0.00 | 0.65 | 14-19 |
| 555 Ribera de San Cosme - Insurg | 12 / 35 | 0.44 | 0.00 | 1-11 |
| 010 Reforma - Ramírez | 3 / 25 | 0.39 | 0.00 | 3-15 |
| 026 Reforma - Versalles | 2 / 15 | 0.37 | 0.04 | 2-12 |
| 085 Rosas Moreno - Sullivan | 8 / 15 | 0.33 | 0.02 | 0-8 |
| 041 Reforma - Av. de la Repúblic | 9 / 31 | 0.28 | 0.00 | 0-12 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 118 (10/19) a 086 (2/13)
2. Llevar **7 bicis** de 113 (8/14) a 012 (2/13)
3. Llevar **9 bicis** de 117 (10/29) a 555 (12/35)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2147 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

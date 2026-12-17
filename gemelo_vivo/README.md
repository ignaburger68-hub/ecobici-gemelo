# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 17/12/2026 08:24 (hora de Ciudad de México).

## Último pronóstico: 17/12 08:24 a 09:24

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
| 085 Rosas Moreno - Sullivan | 0 / 13 | 1.00 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 1.00 | 15-19 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.99 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.93 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 27 / 31 | 0.00 | 0.91 | 29-31 |
| 020 Reforma- Río Támesis | 1 / 21 | 0.90 | 0.00 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 4 / 30 | 0.82 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 7 / 32 | 0.81 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 7 / 23 | 0.58 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 113 (15/15) a 085 (0/13)
2. Llevar **19 bicis** de 117 (27/31) a 555 (7/32)
3. Llevar **11 bicis** de 118 (19/19) a 086 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2150 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

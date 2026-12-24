# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 18:28 (hora de Ciudad de México).

## Último pronóstico: 23/12 18:28 a 19:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 28 / 30 | 0.00 | 0.99 | 26-30 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-2 |
| 116 Londres-Roma | 0 / 23 | 0.99 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.98 | 29-33 |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 0.96 | 11-17 |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.94 | 0.01 | 4-20 |
| 112 Av. Morelos-Abraham González | 2 / 20 | 0.60 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 5 / 15 | 0.53 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 18 / 30 | 0.00 | 0.53 | 21-30 |
| 260 Av. Juárez-Balderas | 10 / 20 | 0.00 | 0.46 | 12-20 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (28/30) a 116 (0/23)
2. Llevar **17 bicis** de 029 (31/33) a 118 (0/19)
3. Llevar **9 bicis** de 086 (17/17) a 041 (0/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2620 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.049 |
| Sin resincronizar | 0.185 | 0.108 |
| Persistencia | 0.181 | 0.095 |
| Persistencia 0/1 | 0.181 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

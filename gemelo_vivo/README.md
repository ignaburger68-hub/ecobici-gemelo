# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 09/12/2026 11:01 (hora de Ciudad de México).

## Último pronóstico: 09/12 11:01 a 12:01

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.3 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 29 / 29 | 0.00 | 1.00 | 23-29 |
| 450 Ramos Arizpe- Av México Teno | 0 / 28 | 0.99 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.99 | 12-17 |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 0.98 | 0.00 | 0-3 |
| 086 Sullivan-Insurgentes | 0 / 10 | 0.98 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 10 / 11 | 0.01 | 0.68 | 5-11 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.57 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 3 / 20 | 0.46 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 2 / 28 | 0.45 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 9 / 12 | 0.04 | 0.41 | 4-12 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 117 (29/29) a 450 (0/28)
2. Llevar **7 bicis** de 118 (17/17) a 086 (0/10)
3. Llevar **4 bicis** de 026 (10/11) a 263 (0/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1603 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.102 | 0.046 |
| Sin resincronizar | 0.213 | 0.095 |
| Persistencia | 0.212 | 0.082 |
| Persistencia 0/1 | 0.212 | 0.082 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 08:37 (hora de Ciudad de México).

## Último pronóstico: 15/12 08:37 a 09:37

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 256 Gómez Farías-Sadi Carnot | 1 / 21 | 0.98 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 2 / 31 | 0.96 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 3 / 27 | 0.96 | 0.00 | 0-2 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.96 | 0.00 | 0-8 |
| 270 De la República-Ponciano Arr | 2 / 31 | 0.94 | 0.00 | 0-3 |
| 260 Av. Juárez-Balderas | 2 / 21 | 0.91 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 3 / 17 | 0.89 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 14 / 15 | 0.00 | 0.83 | 8-15 |
| 085 Rosas Moreno - Sullivan | 3 / 15 | 0.80 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 17 / 19 | 0.00 | 0.77 | 13-19 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 115 (20/26) a 259 (3/27)
2. Llevar **12 bicis** de 118 (17/19) a 256 (1/21)
3. Llevar **8 bicis** de 113 (9/15) a 450 (2/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2008 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.097 | 0.048 |
| Sin resincronizar | 0.199 | 0.101 |
| Persistencia | 0.199 | 0.090 |
| Persistencia 0/1 | 0.199 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

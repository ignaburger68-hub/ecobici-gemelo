# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 06:45 (hora de Ciudad de México).

## Último pronóstico: 04/12 06:45 a 07:45

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.9 °C** · sin lluvia · viento 0 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 107-108 Tolsa-Balderas | 2 / 2 | 1.00 | 0.96 | 0-1 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.98 | 6-11 |
| 113 General Prim-Versalles | 0 / 12 | 0.95 | 0.04 | 1-9 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.77 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 11 / 13 | 0.00 | 0.59 | 6-13 |
| 450 Ramos Arizpe- Av México Teno | 29 / 30 | 0.00 | 0.54 | 22-29 |
| 263 Sadi Carnot - Gómez Farias | 4 / 27 | 0.52 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 7 / 15 | 0.48 | 0.00 | 0-8 |
| 012 Río Lerma - Villalongín | 9 / 13 | 0.00 | 0.42 | 6-13 |
| 256 Gómez Farías-Sadi Carnot | 7 / 20 | 0.39 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 048 (11/11) a 041 (1/28)
2. Llevar **6 bicis** de 085 (11/13) a 263 (4/27)
3. Llevar **8 bicis** de 270 (24/28) a 256 (7/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1225 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.043 |
| Sin resincronizar | 0.222 | 0.092 |
| Persistencia | 0.225 | 0.077 |
| Persistencia 0/1 | 0.225 | 0.077 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

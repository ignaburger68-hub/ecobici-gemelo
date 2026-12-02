# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 14:48 (hora de Ciudad de México).

## Último pronóstico: 02/12 14:48 a 15:48

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.2 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 0.99 | 24-28 |
| 107-108 Tolsa-Balderas | 11 / 11 | 0.05 | 0.99 | 4-11 |
| 048 Independencia - Azueta | 0 / 9 | 0.98 | 0.10 | 0-7 |
| 263 Sadi Carnot - Gómez Farias | 0 / 26 | 0.98 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 10 / 10 | 0.06 | 0.97 | 3-10 |
| 119 Turín-Abraham González | 17 / 18 | 0.00 | 0.94 | 9-17 |
| 115 Roma-Dinamarca | 2 / 22 | 0.88 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 1 / 11 | 0.84 | 0.04 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 1 / 28 | 0.81 | 0.00 | 0-9 |
| 112 Av. Morelos-Abraham González | 1 / 19 | 0.77 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 119 (17/18) a 115 (2/22)
2. Llevar **12 bicis** de 450 (28/28) a 041 (1/28)
3. Llevar **5 bicis** de 107-108 (11/11) a 026 (1/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1116 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.239 | 0.083 |
| Persistencia | 0.241 | 0.060 |
| Persistencia 0/1 | 0.241 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

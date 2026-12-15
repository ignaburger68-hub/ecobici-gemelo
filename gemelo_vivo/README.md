# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 15/12/2026 11:28 (hora de Ciudad de México).

## Último pronóstico: 15/12 11:28 a 12:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.6 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 259 Tómas Alva Edison-Ponciano A | 0 / 27 | 1.00 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 0 / 27 | 0.99 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 28 / 28 | 0.00 | 0.99 | 24-28 |
| 270 De la República-Ponciano Arr | 0 / 32 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 118 Liverpool-Dinamarca | 18 / 18 | 0.00 | 0.98 | 13-18 |
| 048 Independencia - Azueta | 9 / 9 | 0.05 | 0.96 | 2-9 |
| 012 Río Lerma - Villalongín | 1 / 15 | 0.88 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.81 | 0.00 | 0-3 |
| 113 General Prim-Versalles | 12 / 13 | 0.00 | 0.78 | 8-13 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 117 (28/28) a 270 (0/32)
2. Llevar **10 bicis** de 118 (18/18) a 259 (0/27)
3. Llevar **7 bicis** de 113 (12/13) a 041 (0/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2020 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.048 |
| Sin resincronizar | 0.199 | 0.101 |
| Persistencia | 0.198 | 0.091 |
| Persistencia 0/1 | 0.198 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

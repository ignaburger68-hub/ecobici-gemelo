# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 21:31 (hora de Ciudad de México).

## Último pronóstico: 03/12 21:31 a 22:31

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.2 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 107-108 Tolsa-Balderas | 4 / 4 | 0.23 | 0.99 | 2-4 |
| 012 Río Lerma - Villalongín | 0 / 13 | 0.99 | 0.00 | 0-2 |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 0.99 | 28-31 |
| 041 Reforma - Av. de la Repúblic | 29 / 29 | 0.00 | 0.99 | 25-29 |
| 112 Av. Morelos-Abraham González | 20 / 20 | 0.00 | 0.98 | 15-20 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.90 | 28-30 |
| 029 Reforma - Bucareli | 30 / 31 | 0.00 | 0.81 | 23-30 |
| 010 Reforma - Ramírez | 4 / 23 | 0.73 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.69 | 7-11 |
| 113 General Prim-Versalles | 2 / 13 | 0.68 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 450 (31/31) a 010 (4/23)
2. Llevar **9 bicis** de 041 (29/29) a 012 (0/13)
3. Llevar **7 bicis** de 098 (29/30) a 086 (3/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1215 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.104 | 0.043 |
| Sin resincronizar | 0.224 | 0.091 |
| Persistencia | 0.227 | 0.076 |
| Persistencia 0/1 | 0.227 | 0.076 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

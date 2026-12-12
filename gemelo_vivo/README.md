# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 19:15 (hora de Ciudad de México).

## Último pronóstico: 11/12 19:15 a 20:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.2 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 34 / 34 | 0.00 | 1.00 | 28-34 |
| 048 Independencia - Azueta | 8 / 8 | 0.02 | 1.00 | 4-8 |
| 115 Roma-Dinamarca | 0 / 22 | 0.99 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 0 / 13 | 0.99 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 0 / 15 | 0.98 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 21 / 22 | 0.00 | 0.90 | 17-22 |
| 113 General Prim-Versalles | 1 / 12 | 0.90 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.90 | 17-21 |
| 086 Sullivan-Insurgentes | 12 / 13 | 0.02 | 0.85 | 5-13 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 26 | 0.00 | 0.64 | 21-26 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 029 (34/34) a 115 (0/22)
2. Llevar **10 bicis** de 260 (19/21) a 008 (0/13)
3. Llevar **6 bicis** de 048 (8/8) a 113 (1/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1780 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.096 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

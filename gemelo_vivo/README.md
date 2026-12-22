# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 22:25 (hora de Ciudad de México).

## Último pronóstico: 21/12 22:24 a 23:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.3 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 30 / 30 | 0.00 | 0.99 | 27-30 |
| 115 Roma-Dinamarca | 0 / 25 | 0.99 | 0.00 | 0-2 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.98 | 11-16 |
| 450 Ramos Arizpe- Av México Teno | 28 / 29 | 0.00 | 0.89 | 27-29 |
| 041 Reforma - Av. de la Repúblic | 29 / 31 | 0.00 | 0.80 | 25-31 |
| 029 Reforma - Bucareli | 31 / 32 | 0.00 | 0.74 | 27-32 |
| 026 Reforma - Versalles | 2 / 14 | 0.64 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.63 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 1 / 16 | 0.42 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (30/30) a 115 (0/25)
2. Llevar **10 bicis** de 086 (16/16) a 118 (0/19)
3. Llevar **9 bicis** de 041 (29/31) a 026 (2/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2494 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.189 | 0.107 |
| Persistencia | 0.186 | 0.096 |
| Persistencia 0/1 | 0.186 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 22:13 (hora de Ciudad de México).

## Último pronóstico: 16/12 22:13 a 23:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.1 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 15 | 1.00 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 30 / 30 | 0.00 | 0.99 | 27-30 |
| 012 Río Lerma - Villalongín | 14 / 14 | 0.00 | 0.99 | 11-14 |
| 115 Roma-Dinamarca | 0 / 22 | 0.99 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 0 / 16 | 0.98 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 9 / 9 | 0.01 | 0.98 | 5-9 |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 0.95 | 27-32 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.93 | 10-15 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.93 | 26-28 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.90 | 28-30 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 086 (14/15) a 026 (0/15)
2. Llevar **16 bicis** de 270 (30/30) a 115 (0/22)
3. Llevar **15 bicis** de 450 (27/28) a 117 (2/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2136 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.199 | 0.104 |
| Persistencia | 0.196 | 0.095 |
| Persistencia 0/1 | 0.196 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

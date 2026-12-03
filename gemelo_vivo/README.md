# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 17:24 (hora de Ciudad de México).

## Último pronóstico: 03/12 17:24 a 18:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.8 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 29 / 29 | 0.00 | 1.00 | 25-29 |
| 107-108 Tolsa-Balderas | 4 / 4 | 0.39 | 1.00 | 0-4 |
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 1.00 | 6-9 |
| 098 Emilio Dondé-Av. Balderas | 27 / 27 | 0.00 | 1.00 | 25-27 |
| 008 Reforma - General Prim | 13 / 13 | 0.00 | 0.98 | 7-13 |
| 119 Turín-Abraham González | 21 / 21 | 0.00 | 0.98 | 16-21 |
| 086 Sullivan-Insurgentes | 15 / 16 | 0.00 | 0.97 | 8-16 |
| 029 Reforma - Bucareli | 24 / 29 | 0.00 | 0.95 | 24-29 |
| 260 Av. Juárez-Balderas | 13 / 19 | 0.00 | 0.94 | 16-19 |
| 003 Reforma - Insurgentes | 23 / 26 | 0.00 | 0.89 | 21-26 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (29/29) a 255 (1/32)
2. Llevar **16 bicis** de 029 (24/29) a 263 (3/27)
3. Llevar **11 bicis** de 260 (13/19) a 041 (9/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1198 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.105 | 0.042 |
| Sin resincronizar | 0.226 | 0.090 |
| Persistencia | 0.231 | 0.072 |
| Persistencia 0/1 | 0.231 | 0.072 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

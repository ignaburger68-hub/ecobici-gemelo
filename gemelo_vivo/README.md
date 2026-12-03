# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 17:38 (hora de Ciudad de México).

## Último pronóstico: 03/12 17:38 a 18:38

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.9 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 30 / 30 | 0.00 | 1.00 | 27-30 |
| 555 Ribera de San Cosme - Insurg | 29 / 29 | 0.00 | 1.00 | 27-29 |
| 107-108 Tolsa-Balderas | 6 / 6 | 0.10 | 1.00 | 4-6 |
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 0.99 | 7-9 |
| 260 Av. Juárez-Balderas | 16 / 19 | 0.00 | 0.99 | 16-19 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.01 | 0.97 | 8-16 |
| 119 Turín-Abraham González | 22 / 23 | 0.00 | 0.92 | 19-23 |
| 003 Reforma - Insurgentes | 25 / 26 | 0.00 | 0.90 | 22-26 |
| 098 Emilio Dondé-Av. Balderas | 25 / 27 | 0.00 | 0.88 | 24-27 |
| 008 Reforma - General Prim | 12 / 13 | 0.03 | 0.86 | 4-12 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (29/29) a 255 (4/32)
2. Llevar **17 bicis** de 029 (30/30) a 263 (5/27)
3. Llevar **9 bicis** de 260 (16/19) a 031 (15/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1199 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.105 | 0.042 |
| Sin resincronizar | 0.226 | 0.090 |
| Persistencia | 0.230 | 0.073 |
| Persistencia 0/1 | 0.230 | 0.073 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

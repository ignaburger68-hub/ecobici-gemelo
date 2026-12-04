# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 18:07 (hora de Ciudad de México).

## Último pronóstico: 03/12 18:07 a 19:07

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
| 107-108 Tolsa-Balderas | 5 / 5 | 0.12 | 1.00 | 2-5 |
| 555 Ribera de San Cosme - Insurg | 26 / 29 | 0.00 | 1.00 | 27-29 |
| 029 Reforma - Bucareli | 30 / 30 | 0.00 | 1.00 | 29-30 |
| 098 Emilio Dondé-Av. Balderas | 28 / 28 | 0.00 | 1.00 | 25-28 |
| 260 Av. Juárez-Balderas | 15 / 19 | 0.00 | 0.99 | 18-19 |
| 048 Independencia - Azueta | 8 / 9 | 0.00 | 0.98 | 7-9 |
| 026 Reforma - Versalles | 11 / 12 | 0.00 | 0.96 | 8-12 |
| 041 Reforma - Av. de la Repúblic | 27 / 30 | 0.00 | 0.87 | 27-30 |
| 003 Reforma - Insurgentes | 23 / 26 | 0.00 | 0.87 | 21-26 |
| 119 Turín-Abraham González | 18 / 20 | 0.00 | 0.85 | 15-20 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 555 (26/29) a 263 (8/27)
2. Llevar **13 bicis** de 260 (15/19) a 255 (13/32)
3. Llevar **12 bicis** de 029 (30/30) a 031 (12/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1201 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

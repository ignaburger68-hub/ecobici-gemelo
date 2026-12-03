# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 17:53 (hora de Ciudad de México).

## Último pronóstico: 03/12 17:53 a 18:53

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
| 029 Reforma - Bucareli | 29 / 29 | 0.00 | 1.00 | 26-29 |
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 1.00 | 7-9 |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 1.00 | 18-19 |
| 107-108 Tolsa-Balderas | 6 / 6 | 0.06 | 1.00 | 4-6 |
| 555 Ribera de San Cosme - Insurg | 28 / 29 | 0.00 | 1.00 | 27-29 |
| 003 Reforma - Insurgentes | 25 / 25 | 0.00 | 1.00 | 20-25 |
| 026 Reforma - Versalles | 12 / 12 | 0.00 | 0.99 | 7-12 |
| 116 Londres-Roma | 15 / 16 | 0.00 | 0.99 | 11-16 |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.01 | 0.98 | 7-15 |
| 119 Turín-Abraham González | 21 / 23 | 0.00 | 0.88 | 18-23 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 260 (19/19) a 263 (7/27)
2. Llevar **18 bicis** de 555 (28/29) a 255 (10/32)
3. Llevar **12 bicis** de 029 (29/29) a 031 (14/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1200 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 20:19 (hora de Ciudad de México).

## Último pronóstico: 16/12 20:19 a 21:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 22 | 0.99 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 27 / 27 | 0.00 | 0.98 | 22-27 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.98 | 14-20 |
| 041 Reforma - Av. de la Repúblic | 29 / 29 | 0.00 | 0.97 | 19-28 |
| 115 Roma-Dinamarca | 1 / 21 | 0.92 | 0.00 | 0-3 |
| 029 Reforma - Bucareli | 30 / 31 | 0.00 | 0.87 | 27-31 |
| 098 Emilio Dondé-Av. Balderas | 28 / 30 | 0.00 | 0.79 | 26-30 |
| 008 Reforma - General Prim | 1 / 14 | 0.79 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 29 / 34 | 0.00 | 0.75 | 26-34 |
| 048 Independencia - Azueta | 7 / 10 | 0.01 | 0.70 | 6-10 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 260 (20/20) a 115 (1/21)
2. Llevar **15 bicis** de 555 (29/34) a 112 (0/22)
3. Llevar **9 bicis** de 029 (30/31) a 026 (3/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2128 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.104 |
| Persistencia | 0.197 | 0.094 |
| Persistencia 0/1 | 0.197 | 0.094 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

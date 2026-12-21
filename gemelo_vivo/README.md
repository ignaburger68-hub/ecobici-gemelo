# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 17:36 (hora de Ciudad de México).

## Último pronóstico: 21/12 17:35 a 18:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 29 / 29 | 0.00 | 0.99 | 23-29 |
| 260 Av. Juárez-Balderas | 16 / 18 | 0.00 | 0.99 | 15-18 |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 0.99 | 9-15 |
| 020 Reforma- Río Támesis | 18 / 18 | 0.00 | 0.96 | 9-17 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.93 | 0.00 | 0-10 |
| 118 Liverpool-Dinamarca | 2 / 18 | 0.78 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 1 / 16 | 0.71 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 3 / 19 | 0.71 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 17 / 30 | 0.00 | 0.67 | 23-30 |
| 010 Reforma - Ramírez | 2 / 26 | 0.59 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 260 (16/18) a 041 (0/31)
2. Llevar **11 bicis** de 086 (15/15) a 118 (2/18)
3. Llevar **11 bicis** de 029 (29/29) a 114 (3/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2474 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.190 | 0.107 |
| Persistencia | 0.187 | 0.095 |
| Persistencia 0/1 | 0.187 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

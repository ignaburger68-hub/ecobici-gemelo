# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 20:24 (hora de Ciudad de México).

## Último pronóstico: 29/12 20:24 a 21:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.8 °C** · sin lluvia · viento 5 km/h · día hábil

El clima multiplica los **retiros por 0.74** y las **devoluciones por 0.79** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 0.99 | 11-15 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.90 | 16-20 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.76 | 0.00 | 0-5 |
| 029 Reforma - Bucareli | 29 / 31 | 0.00 | 0.72 | 26-31 |
| 010 Reforma - Ramírez | 3 / 26 | 0.70 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 2 / 16 | 0.49 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 3 / 27 | 0.35 | 0.00 | 1-7 |
| 041 Reforma - Av. de la Repúblic | 23 / 28 | 0.00 | 0.25 | 18-27 |
| 031 Hamburgo - Insurgentes | 33 / 36 | 0.00 | 0.24 | 26-35 |
| 003 Reforma - Insurgentes | 27 / 30 | 0.00 | 0.18 | 19-28 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 086 (15/15) a 010 (3/26)
2. Llevar **12 bicis** de 260 (19/20) a 114 (1/23)
3. Llevar **9 bicis** de 029 (29/31) a 008 (2/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3055 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.177 | 0.107 |
| Persistencia | 0.166 | 0.090 |
| Persistencia 0/1 | 0.166 | 0.090 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 20:02 (hora de Ciudad de México).

## Último pronóstico: 02/12 20:02 a 21:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 19 | 1.00 | 0.00 | 0-6 |
| 263 Sadi Carnot - Gómez Farias | 26 / 26 | 0.00 | 1.00 | 24-26 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 1.00 | 25-28 |
| 260 Av. Juárez-Balderas | 14 / 14 | 0.00 | 0.99 | 9-14 |
| 008 Reforma - General Prim | 0 / 13 | 0.99 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 24 / 24 | 0.00 | 0.99 | 15-23 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.97 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 25 / 25 | 0.00 | 0.95 | 18-25 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.92 | 26-28 |
| 270 De la República-Ponciano Arr | 22 / 23 | 0.00 | 0.92 | 19-23 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 555 (24/24) a 114 (0/19)
2. Llevar **15 bicis** de 450 (28/28) a 117 (1/26)
3. Llevar **10 bicis** de 260 (14/14) a 116 (2/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1138 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.038 |
| Sin resincronizar | 0.237 | 0.085 |
| Persistencia | 0.240 | 0.064 |
| Persistencia 0/1 | 0.240 | 0.064 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

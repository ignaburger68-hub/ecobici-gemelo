# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 05:25 (hora de Ciudad de México).

## Último pronóstico: 10/12 22:48 a 23:48

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.7 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.72** y las **devoluciones por 0.78** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 026 Reforma - Versalles | 0 / 10 | 1.00 | 0.00 | 0-1 |
| 115 Roma-Dinamarca | 0 / 22 | 1.00 | 0.00 | 0-2 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 1.00 | 26-28 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-2 |
| 031 Hamburgo - Insurgentes | 1 / 32 | 0.94 | 0.00 | 0-2 |
| 113 General Prim-Versalles | 1 / 13 | 0.82 | 0.00 | 0-2 |
| 263 Sadi Carnot - Gómez Farias | 24 / 25 | 0.00 | 0.68 | 22-25 |
| 260 Av. Juárez-Balderas | 18 / 19 | 0.00 | 0.59 | 13-19 |
| 270 De la República-Ponciano Arr | 23 / 25 | 0.00 | 0.48 | 18-24 |
| 008 Reforma - General Prim | 2 / 13 | 0.44 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 450 (28/28) a 031 (1/32)
2. Llevar **11 bicis** de 270 (23/25) a 115 (0/22)
3. Llevar **7 bicis** de 263 (24/25) a 026 (0/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1728 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.047 |
| Sin resincronizar | 0.208 | 0.096 |
| Persistencia | 0.205 | 0.087 |
| Persistencia 0/1 | 0.205 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

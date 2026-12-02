# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 15:16 (hora de Ciudad de México).

## Último pronóstico: 02/12 15:16 a 16:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.2 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 0.99 | 23-28 |
| 116 Londres-Roma | 21 / 21 | 0.00 | 0.98 | 15-21 |
| 107-108 Tolsa-Balderas | 14 / 14 | 0.02 | 0.97 | 5-13 |
| 118 Liverpool-Dinamarca | 0 / 17 | 0.96 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 0 / 21 | 0.96 | 0.01 | 1-11 |
| 119 Turín-Abraham González | 16 / 17 | 0.00 | 0.90 | 10-17 |
| 026 Reforma - Versalles | 1 / 11 | 0.89 | 0.01 | 0-5 |
| 114 Lucerna-Abraham González | 18 / 19 | 0.00 | 0.88 | 15-19 |
| 112 Av. Morelos-Abraham González | 1 / 19 | 0.78 | 0.00 | 0-8 |
| 086 Sullivan-Insurgentes | 9 / 14 | 0.00 | 0.77 | 8-14 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 116 (21/21) a 118 (0/17)
2. Llevar **7 bicis** de 107-108 (14/14) a 026 (1/11)
3. Llevar **9 bicis** de 119 (16/17) a 115 (0/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1118 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.036 |
| Sin resincronizar | 0.239 | 0.083 |
| Persistencia | 0.241 | 0.060 |
| Persistencia 0/1 | 0.241 | 0.060 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

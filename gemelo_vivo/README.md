# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 16:13 (hora de Ciudad de México).

## Último pronóstico: 02/12 16:13 a 17:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.8 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 18 / 19 | 0.00 | 0.93 | 14-19 |
| 107-108 Tolsa-Balderas | 11 / 11 | 0.04 | 0.93 | 5-11 |
| 113 General Prim-Versalles | 13 / 14 | 0.00 | 0.90 | 9-14 |
| 260 Av. Juárez-Balderas | 10 / 14 | 0.00 | 0.89 | 12-14 |
| 031 Hamburgo - Insurgentes | 26 / 28 | 0.00 | 0.88 | 22-28 |
| 086 Sullivan-Insurgentes | 10 / 14 | 0.00 | 0.80 | 9-14 |
| 085 Rosas Moreno - Sullivan | 11 / 13 | 0.00 | 0.80 | 8-13 |
| 119 Turín-Abraham González | 13 / 18 | 0.00 | 0.79 | 13-18 |
| 450 Ramos Arizpe- Av México Teno | 26 / 28 | 0.00 | 0.75 | 24-28 |
| 114 Lucerna-Abraham González | 14 / 18 | 0.00 | 0.61 | 12-18 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 031 (26/28) a 263 (1/26)
2. Llevar **10 bicis** de 112 (18/19) a 117 (11/28)
3. Llevar **8 bicis** de 260 (10/14) a 003 (5/27)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1122 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.037 |
| Sin resincronizar | 0.239 | 0.083 |
| Persistencia | 0.241 | 0.061 |
| Persistencia 0/1 | 0.241 | 0.061 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

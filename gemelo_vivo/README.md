# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 09:57 (hora de Ciudad de México).

## Último pronóstico: 21/12 09:57 a 10:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 17 | 1.00 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.90 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 1 / 20 | 0.85 | 0.00 | 0-4 |
| 113 General Prim-Versalles | 11 / 13 | 0.00 | 0.85 | 10-13 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.78 | 0.00 | 0-5 |
| 116 Londres-Roma | 20 / 22 | 0.00 | 0.73 | 17-22 |
| 114 Lucerna-Abraham González | 20 / 23 | 0.00 | 0.71 | 18-23 |
| 119 Turín-Abraham González | 3 / 28 | 0.54 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 3 / 15 | 0.32 | 0.00 | 1-7 |
| 450 Ramos Arizpe- Av México Teno | 3 / 31 | 0.28 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (11/13) a 086 (0/17)
2. Llevar **13 bicis** de 114 (20/23) a 003 (1/30)
3. Llevar **12 bicis** de 116 (20/22) a 260 (1/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2442 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.108 |
| Persistencia | 0.187 | 0.097 |
| Persistencia 0/1 | 0.187 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

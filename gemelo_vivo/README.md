# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 05:53 (hora de Ciudad de México).

## Último pronóstico: 25/12 22:46 a 23:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 0 / 14 | 1.00 | 0.00 | 0-1 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.64 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 1 / 14 | 0.63 | 0.00 | 0-2 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.57 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 2 / 8 | 0.28 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 2 / 24 | 0.27 | 0.00 | 0-3 |
| 256 Gómez Farías-Sadi Carnot | 3 / 23 | 0.09 | 0.00 | 1-5 |
| 260 Av. Juárez-Balderas | 17 / 20 | 0.00 | 0.08 | 14-19 |
| 020 Reforma- Río Támesis | 4 / 21 | 0.07 | 0.00 | 1-5 |
| 086 Sullivan-Insurgentes | 5 / 15 | 0.04 | 0.00 | 2-7 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 260 (17/20) a 113 (0/14)
2. Llevar **10 bicis** de 116 (18/22) a 041 (2/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2784 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 11:10 (hora de Ciudad de México).

## Último pronóstico: 11/12 11:10 a 12:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.2 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 19 / 19 | 0.00 | 0.99 | 12-19 |
| 116 Londres-Roma | 22 / 22 | 0.00 | 0.99 | 14-22 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.98 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 1 / 7 | 0.93 | 0.03 | 0-4 |
| 114 Lucerna-Abraham González | 21 / 22 | 0.00 | 0.79 | 16-22 |
| 086 Sullivan-Insurgentes | 2 / 13 | 0.74 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 2 / 20 | 0.72 | 0.00 | 0-8 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.72 | 10-15 |
| 115 Roma-Dinamarca | 25 / 26 | 0.00 | 0.71 | 17-25 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.56 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 116 (22/22) a 041 (0/31)
2. Llevar **5 bicis** de 118 (19/19) a 048 (1/7)
3. Llevar **7 bicis** de 114 (21/22) a 086 (2/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1746 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.099 | 0.047 |
| Sin resincronizar | 0.205 | 0.096 |
| Persistencia | 0.204 | 0.088 |
| Persistencia 0/1 | 0.204 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

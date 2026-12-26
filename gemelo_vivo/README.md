# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 22:32 (hora de Ciudad de México).

## Último pronóstico: 25/12 22:32 a 23:32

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
| 113 General Prim-Versalles | 0 / 14 | 0.99 | 0.00 | 0-1 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.71 | 17-20 |
| 026 Reforma - Versalles | 1 / 14 | 0.67 | 0.00 | 0-2 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.47 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 2 / 24 | 0.34 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 2 / 23 | 0.26 | 0.00 | 0-4 |
| 256 Gómez Farías-Sadi Carnot | 3 / 23 | 0.11 | 0.00 | 1-5 |
| 020 Reforma- Río Támesis | 4 / 21 | 0.10 | 0.00 | 1-5 |
| 048 Independencia - Azueta | 3 / 9 | 0.07 | 0.00 | 1-4 |
| 117 Londres-Nápoles | 5 / 29 | 0.04 | 0.00 | 2-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 260 (19/20) a 113 (0/14)
2. Llevar **12 bicis** de 116 (18/22) a 041 (2/29)
3. Llevar **5 bicis** de 085 (8/12) a 026 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2779 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.088 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.171 | 0.092 |
| Persistencia 0/1 | 0.171 | 0.092 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

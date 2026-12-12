# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 10:21 (hora de Ciudad de México).

## Último pronóstico: 12/12 10:20 a 11:20

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.1 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 9 | 0.99 | 0.01 | 0-5 |
| 010 Reforma - Ramírez | 27 / 27 | 0.00 | 0.97 | 18-27 |
| 260 Av. Juárez-Balderas | 1 / 21 | 0.91 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 4 / 30 | 0.75 | 0.00 | 0-8 |
| 029 Reforma - Bucareli | 3 / 32 | 0.72 | 0.00 | 0-8 |
| 020 Reforma- Río Támesis | 3 / 23 | 0.71 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 3 / 15 | 0.53 | 0.00 | 0-6 |
| 117 Londres-Nápoles | 3 / 30 | 0.35 | 0.00 | 0-8 |
| 031 Hamburgo - Insurgentes | 5 / 37 | 0.30 | 0.00 | 0-9 |
| 119 Turín-Abraham González | 25 / 27 | 0.00 | 0.25 | 17-26 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 010 (27/27) a 041 (4/30)
2. Llevar **11 bicis** de 119 (25/27) a 260 (1/21)
3. Llevar **16 bicis** de 107-108 (54/59) a 029 (3/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1803 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 16:13 (hora de Ciudad de México).

## Último pronóstico: 29/11 16:13 a 17:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.5 °C** · sin lluvia · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.78** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 19 / 19 | 0.00 | 0.98 | 13-19 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.98 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 22 | 0.98 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 0 / 21 | 0.97 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 0 / 17 | 0.97 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 10 / 10 | 0.03 | 0.97 | 4-10 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.89 | 29-33 |
| 119 Turín-Abraham González | 24 / 25 | 0.00 | 0.88 | 20-25 |
| 115 Roma-Dinamarca | 1 / 19 | 0.82 | 0.00 | 0-5 |
| 107-108 Tolsa-Balderas | 55 / 56 | 0.00 | 0.80 | 50-56 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 119 (24/25) a 118 (0/19)
2. Llevar **12 bicis** de 029 (32/33) a 112 (0/21)
3. Llevar **10 bicis** de 260 (19/19) a 115 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

909 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

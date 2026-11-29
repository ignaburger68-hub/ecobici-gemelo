# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 15:02 (hora de Ciudad de México).

## Último pronóstico: 29/11 15:02 a 16:02

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.3 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.99 | 7-11 |
| 260 Av. Juárez-Balderas | 16 / 16 | 0.00 | 0.98 | 11-16 |
| 020 Reforma- Río Támesis | 0 / 22 | 0.97 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 30 / 31 | 0.00 | 0.91 | 26-31 |
| 119 Turín-Abraham González | 23 / 25 | 0.00 | 0.86 | 21-25 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.70 | 28-33 |
| 012 Río Lerma - Villalongín | 1 / 11 | 0.68 | 0.01 | 0-6 |
| 010 Reforma - Ramírez | 2 / 25 | 0.63 | 0.00 | 0-6 |
| 107-108 Tolsa-Balderas | 51 / 54 | 0.00 | 0.63 | 48-54 |
| 112 Av. Morelos-Abraham González | 2 / 21 | 0.55 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 270 (30/31) a 020 (0/22)
2. Llevar **10 bicis** de 260 (16/16) a 010 (2/25)
3. Llevar **12 bicis** de 119 (23/25) a 031 (2/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

904 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

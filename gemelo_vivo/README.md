# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 15:16 (hora de Ciudad de México).

## Último pronóstico: 29/11 15:16 a 16:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.1 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.78** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.99 | 6-11 |
| 012 Río Lerma - Villalongín | 0 / 11 | 0.99 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 16 / 16 | 0.00 | 0.98 | 12-16 |
| 020 Reforma- Río Támesis | 0 / 22 | 0.98 | 0.00 | 0-5 |
| 119 Turín-Abraham González | 23 / 25 | 0.00 | 0.86 | 21-25 |
| 259 Tómas Alva Edison-Ponciano A | 23 / 24 | 0.00 | 0.83 | 21-24 |
| 270 De la República-Ponciano Arr | 28 / 31 | 0.00 | 0.77 | 26-31 |
| 107-108 Tolsa-Balderas | 53 / 55 | 0.00 | 0.76 | 50-55 |
| 029 Reforma - Bucareli | 31 / 33 | 0.00 | 0.74 | 28-33 |
| 008 Reforma - General Prim | 1 / 17 | 0.61 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 260 (16/16) a 020 (0/22)
2. Llevar **14 bicis** de 119 (23/25) a 010 (2/25)
3. Llevar **7 bicis** de 270 (28/31) a 012 (0/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

905 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

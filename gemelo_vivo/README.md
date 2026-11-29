# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 13:22 (hora de Ciudad de México).

## Último pronóstico: 29/11 13:22 a 14:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.1 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más frío (< −3 °C) | 1.000 | 1.000 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.99 | 0.00 | 0-2 |
| 086 Sullivan-Insurgentes | 0 / 13 | 0.99 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 0 / 21 | 0.99 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 0 / 17 | 0.98 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 0 / 15 | 0.98 | 0.00 | 0-4 |
| 003 Reforma - Insurgentes | 0 / 31 | 0.98 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 0 / 22 | 0.98 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 11 / 11 | 0.02 | 0.98 | 4-11 |
| 260 Av. Juárez-Balderas | 15 / 15 | 0.01 | 0.95 | 7-15 |
| 107-108 Tolsa-Balderas | 11 / 11 | 0.07 | 0.93 | 2-10 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 260 (15/15) a 086 (0/13)
2. Llevar **14 bicis** de 259 (23/24) a 003 (0/31)
3. Llevar **6 bicis** de 048 (11/11) a 026 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

897 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

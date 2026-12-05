# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 07:40 (hora de Ciudad de México).

## Último pronóstico: 05/12 07:40 a 08:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.8 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 0 / 27 | 0.99 | 0.00 | 0-5 |
| 107-108 Tolsa-Balderas | 23 / 23 | 0.00 | 0.95 | 19-23 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.73 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 1 / 26 | 0.60 | 0.00 | 0-6 |
| 008 Reforma - General Prim | 1 / 16 | 0.54 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 1 / 27 | 0.50 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.47 | 0.00 | 0-4 |
| 112 Av. Morelos-Abraham González | 3 / 20 | 0.37 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 2 / 30 | 0.34 | 0.00 | 1-8 |
| 048 Independencia - Azueta | 8 / 10 | 0.00 | 0.33 | 5-10 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 107-108 (23/23) a 117 (0/27)
2. Llevar **3 bicis** de 048 (8/10) a 003 (1/30)
3. Llevar **6 bicis** de 260 (15/19) a 010 (1/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1301 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

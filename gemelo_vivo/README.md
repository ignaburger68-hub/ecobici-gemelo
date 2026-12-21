# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 12:05 (hora de Ciudad de México).

## Último pronóstico: 21/12 12:05 a 13:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.1 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 32 | 0.90 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 1 / 27 | 0.85 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 1 / 19 | 0.85 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.82 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 1 / 28 | 0.78 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 3 / 26 | 0.72 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 30 / 31 | 0.00 | 0.68 | 26-31 |
| 260 Av. Juárez-Balderas | 2 / 19 | 0.58 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 098 (30/31) a 086 (0/16)
2. Llevar **11 bicis** de 117 (24/30) a 041 (1/32)
3. Llevar **6 bicis** de 098 (30/31) a 048 (0/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2451 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.108 |
| Persistencia | 0.187 | 0.096 |
| Persistencia 0/1 | 0.187 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

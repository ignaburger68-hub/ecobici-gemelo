# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 11:06 (hora de Ciudad de México).

## Último pronóstico: 19/12 11:06 a 12:06

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.6 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 12 / 12 | 0.00 | 0.98 | 8-12 |
| 270 De la República-Ponciano Arr | 31 / 32 | 0.00 | 0.95 | 28-32 |
| 026 Reforma - Versalles | 13 / 14 | 0.00 | 0.84 | 9-14 |
| 041 Reforma - Av. de la Repúblic | 25 / 29 | 0.00 | 0.82 | 22-29 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.75 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 7 / 10 | 0.01 | 0.50 | 5-10 |
| 450 Ramos Arizpe- Av México Teno | 28 / 30 | 0.00 | 0.50 | 25-30 |
| 031 Hamburgo - Insurgentes | 28 / 32 | 0.00 | 0.36 | 24-32 |
| 107-108 Tolsa-Balderas | 2 / 58 | 0.32 | 0.00 | 1-8 |
| 010 Reforma - Ramírez | 4 / 25 | 0.30 | 0.00 | 1-11 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 041 (25/29) a 112 (1/23)
2. Llevar **20 bicis** de 270 (31/32) a 107-108 (2/58)
3. Llevar **7 bicis** de 026 (13/14) a 010 (4/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2305 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

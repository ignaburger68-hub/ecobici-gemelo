# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 11:20 (hora de Ciudad de México).

## Último pronóstico: 19/12 11:20 a 12:20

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
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.98 | 9-14 |
| 113 General Prim-Versalles | 12 / 12 | 0.00 | 0.97 | 8-12 |
| 041 Reforma - Av. de la Repúblic | 24 / 30 | 0.00 | 0.62 | 20-30 |
| 107-108 Tolsa-Balderas | 1 / 58 | 0.57 | 0.00 | 0-7 |
| 048 Independencia - Azueta | 7 / 10 | 0.01 | 0.51 | 5-10 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.50 | 0.00 | 1-7 |
| 031 Hamburgo - Insurgentes | 30 / 33 | 0.00 | 0.49 | 26-33 |
| 270 De la República-Ponciano Arr | 26 / 32 | 0.00 | 0.48 | 24-32 |
| 008 Reforma - General Prim | 2 / 13 | 0.45 | 0.01 | 0-7 |
| 098 Emilio Dondé-Av. Balderas | 24 / 28 | 0.00 | 0.33 | 22-28 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 041 (24/30) a 112 (2/23)
2. Llevar **8 bicis** de 026 (14/14) a 010 (4/25)
3. Llevar **6 bicis** de 113 (12/12) a 107-108 (1/58)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2306 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 10:23 (hora de Ciudad de México).

## Último pronóstico: 19/12 10:23 a 11:23

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.8 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 28 / 28 | 0.00 | 0.99 | 25-28 |
| 113 General Prim-Versalles | 12 / 12 | 0.00 | 0.99 | 8-12 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.81 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 26 / 29 | 0.00 | 0.76 | 20-29 |
| 270 De la República-Ponciano Arr | 28 / 31 | 0.00 | 0.50 | 23-31 |
| 026 Reforma - Versalles | 11 / 14 | 0.01 | 0.49 | 6-14 |
| 048 Independencia - Azueta | 7 / 10 | 0.00 | 0.48 | 5-10 |
| 031 Hamburgo - Insurgentes | 28 / 32 | 0.00 | 0.40 | 24-32 |
| 008 Reforma - General Prim | 3 / 14 | 0.31 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 3 / 16 | 0.30 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 041 (26/29) a 112 (1/23)
2. Llevar **10 bicis** de 098 (28/28) a 029 (4/31)
3. Llevar **5 bicis** de 113 (12/12) a 086 (3/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2302 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

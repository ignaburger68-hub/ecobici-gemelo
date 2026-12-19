# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 09:53 (hora de Ciudad de México).

## Último pronóstico: 19/12 09:53 a 10:53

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
| 113 General Prim-Versalles | 12 / 12 | 0.00 | 0.98 | 8-12 |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 0.97 | 24-31 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.78 | 14-17 |
| 098 Emilio Dondé-Av. Balderas | 26 / 27 | 0.00 | 0.77 | 24-27 |
| 112 Av. Morelos-Abraham González | 2 / 23 | 0.58 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 2 / 14 | 0.49 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 2 / 13 | 0.49 | 0.00 | 0-6 |
| 029 Reforma - Bucareli | 3 / 32 | 0.37 | 0.00 | 1-12 |
| 048 Independencia - Azueta | 7 / 10 | 0.01 | 0.33 | 4-10 |
| 107-108 Tolsa-Balderas | 3 / 59 | 0.32 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 270 (31/31) a 112 (2/23)
2. Llevar **8 bicis** de 098 (26/27) a 029 (3/32)
3. Llevar **5 bicis** de 113 (12/12) a 086 (2/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2300 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

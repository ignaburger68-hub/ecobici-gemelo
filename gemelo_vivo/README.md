# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 09:39 (hora de Ciudad de México).

## Último pronóstico: 19/12 09:39 a 10:39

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
| 118 Liverpool-Dinamarca | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 113 General Prim-Versalles | 12 / 12 | 0.00 | 0.98 | 8-12 |
| 107-108 Tolsa-Balderas | 1 / 59 | 0.78 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.76 | 6-10 |
| 098 Emilio Dondé-Av. Balderas | 26 / 27 | 0.00 | 0.71 | 24-27 |
| 086 Sullivan-Insurgentes | 1 / 13 | 0.68 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 1 / 22 | 0.68 | 0.00 | 0-9 |
| 270 De la República-Ponciano Arr | 29 / 31 | 0.00 | 0.57 | 24-31 |
| 008 Reforma - General Prim | 2 / 14 | 0.54 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 23 / 29 | 0.00 | 0.42 | 19-29 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 118 (17/17) a 107-108 (1/59)
2. Llevar **9 bicis** de 041 (23/29) a 010 (1/22)
3. Llevar **5 bicis** de 048 (9/10) a 086 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2299 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

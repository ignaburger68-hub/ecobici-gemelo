# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 07:20 (hora de Ciudad de México).

## Último pronóstico: 20/12 07:19 a 08:19

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.5 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 19 | 1.00 | 0.00 | 0-2 |
| 003 Reforma - Insurgentes | 0 / 19 | 0.99 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 31 / 31 | 0.00 | 0.99 | 28-31 |
| 113 General Prim-Versalles | 0 / 13 | 0.99 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 17 / 18 | 0.00 | 0.52 | 14-18 |
| 115 Roma-Dinamarca | 2 / 24 | 0.17 | 0.00 | 1-6 |
| 555 Ribera de San Cosme - Insurg | 27 / 32 | 0.00 | 0.15 | 23-31 |
| 010 Reforma - Ramírez | 3 / 26 | 0.14 | 0.00 | 1-7 |
| 041 Reforma - Av. de la Repúblic | 5 / 28 | 0.07 | 0.00 | 2-9 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 270 (31/31) a 086 (0/15)
2. Llevar **7 bicis** de 260 (17/18) a 114 (0/19)
3. Llevar **5 bicis** de 555 (27/32) a 113 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2360 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

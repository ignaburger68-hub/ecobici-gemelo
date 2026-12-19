# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 13:43 (hora de Ciudad de México).

## Último pronóstico: 19/12 13:43 a 14:43

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 12-15 |
| 098 Emilio Dondé-Av. Balderas | 30 / 31 | 0.00 | 0.91 | 28-31 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.85 | 15-20 |
| 010 Reforma - Ramírez | 1 / 27 | 0.77 | 0.00 | 0-7 |
| 119 Turín-Abraham González | 27 / 29 | 0.00 | 0.72 | 24-29 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.66 | 26-31 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.59 | 0.00 | 1-8 |
| 114 Lucerna-Abraham González | 21 / 23 | 0.00 | 0.57 | 19-23 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 27 | 0.00 | 0.54 | 22-27 |
| 555 Ribera de San Cosme - Insurg | 31 / 35 | 0.00 | 0.39 | 26-35 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 098 (30/31) a 010 (1/27)
2. Llevar **6 bicis** de 113 (15/15) a 086 (2/15)
3. Llevar **10 bicis** de 260 (19/20) a 256 (3/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2316 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

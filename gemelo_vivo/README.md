# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 13:28 (hora de Ciudad de México).

## Último pronóstico: 19/12 13:28 a 14:28

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.1 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 1.00 | 27-30 |
| 113 General Prim-Versalles | 14 / 14 | 0.00 | 0.99 | 11-14 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.99 | 16-20 |
| 010 Reforma - Ramírez | 0 / 26 | 0.95 | 0.00 | 0-7 |
| 119 Turín-Abraham González | 27 / 28 | 0.00 | 0.88 | 24-28 |
| 117 Londres-Nápoles | 27 / 28 | 0.00 | 0.88 | 25-28 |
| 031 Hamburgo - Insurgentes | 30 / 32 | 0.00 | 0.77 | 27-32 |
| 450 Ramos Arizpe- Av México Teno | 26 / 29 | 0.00 | 0.62 | 24-29 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 27 | 0.00 | 0.59 | 23-27 |
| 112 Av. Morelos-Abraham González | 1 / 23 | 0.54 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 098 (30/30) a 010 (0/26)
2. Llevar **12 bicis** de 260 (20/20) a 107-108 (3/57)
3. Llevar **11 bicis** de 119 (27/28) a 112 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2315 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

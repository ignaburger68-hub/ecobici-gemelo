# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 09:29 (hora de Ciudad de México).

## Último pronóstico: 21/12 09:29 a 10:29

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.9 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 1.00 | 11-13 |
| 256 Gómez Farías-Sadi Carnot | 0 / 22 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 0 / 17 | 0.99 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 29 / 31 | 0.00 | 0.96 | 29-31 |
| 270 De la República-Ponciano Arr | 1 / 30 | 0.89 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 18 / 23 | 0.00 | 0.81 | 19-23 |
| 010 Reforma - Ramírez | 1 / 26 | 0.80 | 0.00 | 1-9 |
| 260 Av. Juárez-Balderas | 1 / 20 | 0.78 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 1 / 31 | 0.68 | 0.00 | 0-3 |
| 259 Tómas Alva Edison-Ponciano A | 2 / 27 | 0.59 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 117 (29/31) a 086 (0/17)
2. Llevar **10 bicis** de 113 (13/13) a 270 (1/30)
3. Llevar **15 bicis** de 114 (18/23) a 256 (0/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2440 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.190 | 0.108 |
| Persistencia | 0.187 | 0.097 |
| Persistencia 0/1 | 0.187 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

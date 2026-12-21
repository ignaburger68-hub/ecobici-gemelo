# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 12:33 (hora de Ciudad de México).

## Último pronóstico: 21/12 12:33 a 13:33

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.4 °C** · sin lluvia · viento 9 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 450 Ramos Arizpe- Av México Teno | 0 / 28 | 0.99 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 25 | 0.98 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 0 / 10 | 0.98 | 0.02 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.91 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 2 / 26 | 0.85 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 1 / 19 | 0.82 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 1 / 15 | 0.79 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 4 / 30 | 0.66 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 2 / 16 | 0.66 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 3 / 27 | 0.56 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 098 (29/31) a 041 (1/31)
2. Llevar **13 bicis** de 117 (22/31) a 010 (2/26)
3. Llevar **11 bicis** de 107-108 (20/58) a 555 (4/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2453 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

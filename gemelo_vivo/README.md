# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 13:16 (hora de Ciudad de México).

## Último pronóstico: 21/12 13:16 a 14:16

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
| 010 Reforma - Ramírez | 0 / 26 | 0.99 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 0 / 31 | 0.99 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.79 | 0.00 | 0-6 |
| 259 Tómas Alva Edison-Ponciano A | 1 / 25 | 0.72 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 2 / 27 | 0.71 | 0.00 | 0-6 |
| 555 Ribera de San Cosme - Insurg | 4 / 30 | 0.67 | 0.00 | 0-7 |
| 450 Ramos Arizpe- Av México Teno | 1 / 28 | 0.66 | 0.00 | 0-7 |
| 026 Reforma - Versalles | 2 / 15 | 0.59 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 2 / 30 | 0.56 | 0.00 | 0-7 |
| 260 Av. Juárez-Balderas | 3 / 19 | 0.55 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 107-108 (25/57) a 041 (0/31)
2. Llevar **12 bicis** de 031 (23/34) a 010 (0/26)
3. Llevar **5 bicis** de 113 (8/13) a 555 (4/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2456 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

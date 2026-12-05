# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 08:39 (hora de Ciudad de México).

## Último pronóstico: 05/12 08:39 a 09:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.1 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.82 | 7-11 |
| 107-108 Tolsa-Balderas | 22 / 23 | 0.00 | 0.74 | 17-23 |
| 003 Reforma - Insurgentes | 1 / 31 | 0.69 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 2 / 20 | 0.42 | 0.00 | 0-8 |
| 041 Reforma - Av. de la Repúblic | 3 / 31 | 0.37 | 0.00 | 2-14 |
| 450 Ramos Arizpe- Av México Teno | 29 / 31 | 0.00 | 0.32 | 25-31 |
| 085 Rosas Moreno - Sullivan | 3 / 15 | 0.30 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 3 / 31 | 0.25 | 0.00 | 2-12 |
| 008 Reforma - General Prim | 2 / 17 | 0.25 | 0.00 | 1-7 |
| 086 Sullivan-Insurgentes | 10 / 16 | 0.00 | 0.21 | 8-16 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 048 (10/11) a 003 (1/31)
2. Llevar **7 bicis** de 107-108 (22/23) a 112 (2/20)
3. Llevar **7 bicis** de 450 (29/31) a 041 (3/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1305 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.045 |
| Sin resincronizar | 0.218 | 0.096 |
| Persistencia | 0.219 | 0.080 |
| Persistencia 0/1 | 0.219 | 0.080 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

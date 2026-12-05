# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 08:53 (hora de Ciudad de México).

## Último pronóstico: 05/12 08:53 a 09:53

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
| 048 Independencia - Azueta | 9 / 11 | 0.00 | 0.70 | 7-11 |
| 450 Ramos Arizpe- Av México Teno | 30 / 31 | 0.00 | 0.66 | 26-31 |
| 112 Av. Morelos-Abraham González | 1 / 20 | 0.63 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 1 / 16 | 0.56 | 0.00 | 0-6 |
| 107-108 Tolsa-Balderas | 21 / 23 | 0.00 | 0.56 | 16-23 |
| 086 Sullivan-Insurgentes | 12 / 16 | 0.00 | 0.44 | 10-16 |
| 003 Reforma - Insurgentes | 2 / 31 | 0.36 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 3 / 15 | 0.34 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 3 / 31 | 0.25 | 0.00 | 3-16 |
| 270 De la República-Ponciano Arr | 4 / 31 | 0.15 | 0.00 | 1-13 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 048 (9/11) a 112 (1/20)
2. Llevar **6 bicis** de 450 (30/31) a 008 (1/16)
3. Llevar **6 bicis** de 086 (12/16) a 085 (3/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1306 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 08:24 (hora de Ciudad de México).

## Último pronóstico: 05/12 08:24 a 09:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.8 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 003 Reforma - Insurgentes | 1 / 31 | 0.79 | 0.00 | 0-4 |
| 107-108 Tolsa-Balderas | 22 / 23 | 0.00 | 0.77 | 18-23 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.74 | 7-11 |
| 012 Río Lerma - Villalongín | 1 / 12 | 0.64 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 2 / 27 | 0.41 | 0.00 | 1-11 |
| 115 Roma-Dinamarca | 2 / 27 | 0.39 | 0.00 | 1-8 |
| 041 Reforma - Av. de la Repúblic | 4 / 30 | 0.36 | 0.00 | 1-11 |
| 112 Av. Morelos-Abraham González | 3 / 20 | 0.34 | 0.00 | 0-8 |
| 085 Rosas Moreno - Sullivan | 3 / 15 | 0.28 | 0.00 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 29 / 31 | 0.00 | 0.28 | 24-31 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 107-108 (22/23) a 003 (1/31)
2. Llevar **5 bicis** de 048 (10/11) a 041 (4/30)
3. Llevar **4 bicis** de 450 (29/31) a 012 (1/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1304 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

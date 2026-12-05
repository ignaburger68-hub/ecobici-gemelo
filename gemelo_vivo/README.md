# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 09:36 (hora de Ciudad de México).

## Último pronóstico: 05/12 09:35 a 10:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**15.8 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 0 / 21 | 0.98 | 0.00 | 0-5 |
| 115 Roma-Dinamarca | 0 / 24 | 0.98 | 0.00 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 0.97 | 26-31 |
| 008 Reforma - General Prim | 2 / 17 | 0.59 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 3 / 15 | 0.46 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 3 / 31 | 0.45 | 0.00 | 1-14 |
| 003 Reforma - Insurgentes | 2 / 31 | 0.43 | 0.00 | 0-7 |
| 031 Hamburgo - Insurgentes | 3 / 34 | 0.42 | 0.00 | 1-9 |
| 048 Independencia - Azueta | 8 / 11 | 0.00 | 0.40 | 6-11 |
| 119 Turín-Abraham González | 4 / 26 | 0.33 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 450 (31/31) a 112 (0/21)
2. Llevar **5 bicis** de 048 (8/11) a 115 (0/24)
3. Llevar **5 bicis** de 026 (10/15) a 041 (3/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1309 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 16:01 (hora de Ciudad de México).

## Último pronóstico: 05/12 16:01 a 17:01

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.1 °C** · sin lluvia · viento 9 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 24 | 0.99 | 0.00 | 0-4 |
| 010 Reforma - Ramírez | 0 / 26 | 0.98 | 0.00 | 0-5 |
| 112 Av. Morelos-Abraham González | 0 / 20 | 0.97 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 31 | 0.94 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 11 / 11 | 0.05 | 0.94 | 3-11 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.86 | 0.00 | 0-5 |
| 031 Hamburgo - Insurgentes | 2 / 36 | 0.81 | 0.00 | 0-7 |
| 255 José Rosas Moreno-Guillermo  | 1 / 31 | 0.78 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.72 | 12-20 |
| 008 Reforma - General Prim | 1 / 17 | 0.67 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (19/20) a 115 (0/24)
2. Llevar **14 bicis** de 114 (21/23) a 041 (1/31)
3. Llevar **9 bicis** de 116 (17/20) a 010 (0/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1336 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

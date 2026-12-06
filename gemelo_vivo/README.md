# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 14:49 (hora de Ciudad de México).

## Último pronóstico: 06/12 14:49 a 15:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.6 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 0 / 17 | 0.99 | 0.00 | 0-3 |
| 003 Reforma - Insurgentes | 0 / 29 | 0.99 | 0.00 | 0-4 |
| 012 Río Lerma - Villalongín | 0 / 14 | 0.99 | 0.00 | 0-3 |
| 255 José Rosas Moreno-Guillermo  | 0 / 29 | 0.99 | 0.00 | 0-4 |
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 0.98 | 24-31 |
| 117 Londres-Nápoles | 0 / 27 | 0.97 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.96 | 13-21 |
| 048 Independencia - Azueta | 11 / 11 | 0.02 | 0.95 | 4-11 |
| 010 Reforma - Ramírez | 1 / 27 | 0.89 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 1 / 23 | 0.86 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 029 (31/31) a 003 (0/29)
2. Llevar **10 bicis** de 260 (21/21) a 010 (1/27)
3. Llevar **5 bicis** de 048 (11/11) a 012 (0/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1403 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

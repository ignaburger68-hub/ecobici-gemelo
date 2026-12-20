# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 19:26 (hora de Ciudad de México).

## Último pronóstico: 19/12 19:26 a 20:26

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.6 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 24 | 0.99 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 0 / 10 | 0.99 | 0.01 | 0-4 |
| 003 Reforma - Insurgentes | 0 / 31 | 0.98 | 0.00 | 0-7 |
| 029 Reforma - Bucareli | 1 / 33 | 0.97 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.89 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 1 / 17 | 0.86 | 0.01 | 0-7 |
| 020 Reforma- Río Támesis | 2 / 19 | 0.75 | 0.00 | 0-8 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.73 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 28 / 29 | 0.00 | 0.69 | 23-29 |
| 041 Reforma - Av. de la Repúblic | 3 / 29 | 0.66 | 0.00 | 0-12 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 450 (28/29) a 029 (1/33)
2. Llevar **17 bicis** de 117 (26/31) a 003 (0/31)
3. Llevar **10 bicis** de 116 (18/20) a 010 (0/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2340 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

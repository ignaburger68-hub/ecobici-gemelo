# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 20:54 (hora de Ciudad de México).

## Último pronóstico: 19/12 20:53 a 21:53

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.9 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.95** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 0 / 10 | 0.98 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.97 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 0 / 24 | 0.97 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 0 / 18 | 0.96 | 0.00 | 0-7 |
| 003 Reforma - Insurgentes | 0 / 29 | 0.96 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 1 / 16 | 0.88 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.87 | 0.00 | 0-9 |
| 026 Reforma - Versalles | 1 / 14 | 0.86 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 2 / 23 | 0.74 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 2 / 20 | 0.69 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 119 (23/29) a 010 (0/24)
2. Llevar **14 bicis** de 450 (20/29) a 041 (1/29)
3. Llevar **10 bicis** de 118 (14/16) a 003 (0/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2346 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

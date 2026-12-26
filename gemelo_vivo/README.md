# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 15:30 (hora de Ciudad de México).

## Último pronóstico: 26/12 15:30 a 16:30

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 7 km/h · día fin de semana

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
| 118 Liverpool-Dinamarca | 0 / 19 | 0.97 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 1 / 10 | 0.78 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.76 | 16-21 |
| 450 Ramos Arizpe- Av México Teno | 2 / 30 | 0.53 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 4 / 31 | 0.47 | 0.00 | 0-7 |
| 008 Reforma - General Prim | 2 / 16 | 0.40 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 13 / 15 | 0.00 | 0.39 | 8-15 |
| 003 Reforma - Insurgentes | 3 / 28 | 0.38 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 11 / 15 | 0.00 | 0.32 | 6-15 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (20/21) a 115 (0/24)
2. Llevar **6 bicis** de 012 (13/15) a 118 (0/19)
3. Llevar **4 bicis** de 086 (11/15) a 048 (1/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2820 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

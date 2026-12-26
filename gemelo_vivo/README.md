# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 15:44 (hora de Ciudad de México).

## Último pronóstico: 26/12 15:44 a 16:44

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
| 008 Reforma - General Prim | 0 / 15 | 0.98 | 0.00 | 0-4 |
| 115 Roma-Dinamarca | 0 / 24 | 0.98 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.98 | 16-21 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.97 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 1 / 11 | 0.78 | 0.01 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 1 / 30 | 0.74 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 3 / 31 | 0.60 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 3 / 28 | 0.36 | 0.00 | 0-7 |
| 020 Reforma- Río Támesis | 19 / 22 | 0.00 | 0.23 | 15-21 |
| 086 Sullivan-Insurgentes | 10 / 15 | 0.00 | 0.21 | 5-14 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (21/21) a 115 (0/24)
2. Llevar **11 bicis** de 020 (19/22) a 041 (3/31)
3. Llevar **4 bicis** de 086 (10/15) a 048 (1/11)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2821 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

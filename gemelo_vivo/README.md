# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 13:03 (hora de Ciudad de México).

## Último pronóstico: 20/12 13:03 a 14:03

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.2 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 010 Reforma - Ramírez | 0 / 25 | 0.98 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 0 / 15 | 0.98 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 0.96 | 10-18 |
| 003 Reforma - Insurgentes | 1 / 30 | 0.81 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 30 / 31 | 0.00 | 0.74 | 25-31 |
| 555 Ribera de San Cosme - Insurg | 2 / 32 | 0.74 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.70 | 0.00 | 0-11 |
| 048 Independencia - Azueta | 8 / 9 | 0.04 | 0.70 | 3-9 |
| 026 Reforma - Versalles | 2 / 15 | 0.69 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 3 / 13 | 0.59 | 0.00 | 0-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 260 (18/18) a 010 (0/25)
2. Llevar **15 bicis** de 117 (30/31) a 555 (2/32)
3. Llevar **4 bicis** de 048 (8/9) a 003 (1/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2384 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

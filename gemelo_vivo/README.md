# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 19:18 (hora de Ciudad de México).

## Último pronóstico: 26/12 19:18 a 20:18

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**17.8 °C** · sin lluvia · viento 13 km/h · día fin de semana

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.99** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 10-15 km/h | 1.000 | 1.000 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.99 | 0.00 | 0-3 |
| 010 Reforma - Ramírez | 0 / 25 | 0.98 | 0.00 | 0-6 |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.98 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 0 / 10 | 0.97 | 0.01 | 0-5 |
| 008 Reforma - General Prim | 0 / 16 | 0.96 | 0.01 | 0-8 |
| 115 Roma-Dinamarca | 0 / 24 | 0.92 | 0.00 | 0-9 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.90 | 16-21 |
| 026 Reforma - Versalles | 13 / 14 | 0.00 | 0.89 | 9-14 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.62 | 0.00 | 1-15 |
| 113 General Prim-Versalles | 11 / 14 | 0.00 | 0.48 | 9-14 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 260 (20/21) a 010 (0/25)
2. Llevar **8 bicis** de 026 (13/14) a 118 (0/19)
3. Llevar **7 bicis** de 113 (11/14) a 086 (0/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2836 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

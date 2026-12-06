# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 11:45 (hora de Ciudad de México).

## Último pronóstico: 06/12 11:44 a 12:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.4 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 15 | 1.00 | 0.00 | 0-3 |
| 263 Sadi Carnot - Gómez Farias | 0 / 27 | 1.00 | 0.00 | 0-1 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-4 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.98 | 24-30 |
| 048 Independencia - Azueta | 10 / 10 | 0.02 | 0.97 | 4-10 |
| 010 Reforma - Ramírez | 1 / 25 | 0.96 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 1 / 15 | 0.95 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 29 | 0.95 | 0.00 | 0-7 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.01 | 0.94 | 9-20 |
| 003 Reforma - Insurgentes | 1 / 29 | 0.93 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 098 (30/30) a 041 (2/29)
2. Llevar **12 bicis** de 260 (21/21) a 010 (1/25)
3. Llevar **7 bicis** de 048 (10/10) a 026 (1/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1390 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

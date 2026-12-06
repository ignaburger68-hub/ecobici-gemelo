# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 06/12/2026 12:13 (hora de Ciudad de México).

## Último pronóstico: 06/12 12:13 a 13:13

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
| 256 Gómez Farías-Sadi Carnot | 0 / 19 | 1.00 | 0.00 | 0-2 |
| 010 Reforma - Ramírez | 0 / 25 | 0.99 | 0.00 | 0-4 |
| 117 Londres-Nápoles | 0 / 28 | 0.99 | 0.00 | 0-3 |
| 020 Reforma- Río Támesis | 0 / 21 | 0.99 | 0.00 | 0-6 |
| 003 Reforma - Insurgentes | 0 / 29 | 0.99 | 0.00 | 0-5 |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.98 | 6-11 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.98 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.97 | 24-30 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.96 | 11-21 |
| 041 Reforma - Av. de la Repúblic | 2 / 28 | 0.90 | 0.00 | 0-9 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 260 (21/21) a 010 (0/25)
2. Llevar **17 bicis** de 098 (30/30) a 041 (2/28)
3. Llevar **8 bicis** de 048 (11/11) a 020 (0/21)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1392 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

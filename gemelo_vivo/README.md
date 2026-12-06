# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 05/12/2026 19:51 (hora de Ciudad de México).

## Último pronóstico: 05/12 19:51 a 20:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.2 °C** · sin lluvia · viento 1 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 0 / 15 | 0.98 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 0 / 16 | 0.98 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 0 / 21 | 0.97 | 0.00 | 0-7 |
| 010 Reforma - Ramírez | 1 / 25 | 0.85 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 1 / 24 | 0.79 | 0.00 | 0-8 |
| 116 Londres-Roma | 1 / 17 | 0.78 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.72 | 0.00 | 0-11 |
| 263 Sadi Carnot - Gómez Farias | 1 / 26 | 0.68 | 0.00 | 0-3 |
| 117 Londres-Nápoles | 29 / 30 | 0.00 | 0.63 | 25-30 |
| 260 Av. Juárez-Balderas | 17 / 20 | 0.00 | 0.58 | 12-20 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 260 (17/20) a 020 (0/21)
2. Llevar **13 bicis** de 117 (29/30) a 041 (2/31)
3. Llevar **8 bicis** de 029 (28/32) a 086 (0/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1352 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

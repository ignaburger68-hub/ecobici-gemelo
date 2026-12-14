# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 22:04 (hora de Ciudad de México).

## Último pronóstico: 13/12 22:04 a 23:04

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**13.1 °C** · sin lluvia · viento 3 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.98 | 13-15 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.70 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 2 / 22 | 0.63 | 0.00 | 0-3 |
| 029 Reforma - Bucareli | 27 / 28 | 0.00 | 0.58 | 24-28 |
| 010 Reforma - Ramírez | 2 / 24 | 0.55 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 16 / 17 | 0.00 | 0.47 | 12-17 |
| 085 Rosas Moreno - Sullivan | 11 / 14 | 0.00 | 0.11 | 10-13 |
| 003 Reforma - Insurgentes | 6 / 25 | 0.10 | 0.00 | 1-8 |
| 048 Independencia - Azueta | 5 / 8 | 0.02 | 0.09 | 2-7 |
| 026 Reforma - Versalles | 5 / 11 | 0.09 | 0.00 | 1-6 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (15/15) a 041 (2/22)
2. Llevar **7 bicis** de 029 (27/28) a 086 (1/14)
3. Llevar **9 bicis** de 020 (16/17) a 010 (2/24)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1923 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.201 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

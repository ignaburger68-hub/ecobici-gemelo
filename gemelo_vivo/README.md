# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 12:17 (hora de Ciudad de México).

## Último pronóstico: 13/12 12:17 a 13:17

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**22.8 °C** · sin lluvia · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | mucho más cálido (> 3 °C) | 1.000 | 1.000 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 115 Roma-Dinamarca | 0 / 25 | 0.99 | 0.00 | 0-5 |
| 003 Reforma - Insurgentes | 0 / 26 | 0.99 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 0 / 16 | 0.98 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.96 | 10-15 |
| 041 Reforma - Av. de la Repúblic | 1 / 25 | 0.94 | 0.00 | 0-10 |
| 010 Reforma - Ramírez | 2 / 25 | 0.91 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 1 / 12 | 0.90 | 0.01 | 0-5 |
| 020 Reforma- Río Támesis | 2 / 16 | 0.85 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.78 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 2 / 13 | 0.72 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 113 (15/15) a 041 (1/25)
2. Llevar **14 bicis** de 555 (26/32) a 010 (2/25)
3. Llevar **11 bicis** de 114 (19/22) a 003 (0/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1882 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

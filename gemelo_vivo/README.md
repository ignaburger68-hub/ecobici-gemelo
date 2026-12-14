# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 21:22 (hora de Ciudad de México).

## Último pronóstico: 13/12 21:22 a 22:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.1 °C** · sin lluvia · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 13 / 13 | 0.00 | 0.99 | 10-13 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 13-15 |
| 029 Reforma - Bucareli | 28 / 28 | 0.00 | 0.98 | 24-28 |
| 026 Reforma - Versalles | 9 / 11 | 0.01 | 0.40 | 5-11 |
| 048 Independencia - Azueta | 6 / 8 | 0.02 | 0.35 | 3-8 |
| 010 Reforma - Ramírez | 3 / 25 | 0.31 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 3 / 14 | 0.23 | 0.00 | 1-7 |
| 041 Reforma - Av. de la Repúblic | 5 / 22 | 0.20 | 0.00 | 1-10 |
| 085 Rosas Moreno - Sullivan | 11 / 14 | 0.00 | 0.18 | 9-14 |
| 020 Reforma- Río Támesis | 13 / 17 | 0.00 | 0.18 | 9-16 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (28/28) a 010 (3/25)
2. Llevar **6 bicis** de 012 (13/13) a 041 (5/22)
3. Llevar **4 bicis** de 113 (15/15) a 086 (3/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1920 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

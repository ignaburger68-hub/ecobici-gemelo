# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 21:08 (hora de Ciudad de México).

## Último pronóstico: 13/12 21:07 a 22:07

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
| 012 Río Lerma - Villalongín | 13 / 13 | 0.00 | 0.99 | 11-13 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 12-15 |
| 029 Reforma - Bucareli | 28 / 28 | 0.00 | 0.99 | 25-28 |
| 026 Reforma - Versalles | 9 / 10 | 0.01 | 0.74 | 5-10 |
| 048 Independencia - Azueta | 7 / 8 | 0.01 | 0.68 | 4-8 |
| 086 Sullivan-Insurgentes | 2 / 14 | 0.35 | 0.00 | 1-7 |
| 085 Rosas Moreno - Sullivan | 11 / 14 | 0.00 | 0.24 | 9-14 |
| 116 Londres-Roma | 15 / 20 | 0.00 | 0.19 | 14-20 |
| 020 Reforma- Río Támesis | 12 / 17 | 0.00 | 0.17 | 8-16 |
| 041 Reforma - Av. de la Repúblic | 6 / 22 | 0.15 | 0.00 | 2-13 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 029 (28/28) a 107-108 (21/52)
2. Llevar **5 bicis** de 012 (13/13) a 086 (2/14)
3. Llevar **4 bicis** de 026 (9/10) a 041 (6/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1919 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

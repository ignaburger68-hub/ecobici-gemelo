# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 13/12/2026 21:50 (hora de Ciudad de México).

## Último pronóstico: 13/12 21:50 a 22:50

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
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.99 | 13-15 |
| 029 Reforma - Bucareli | 28 / 28 | 0.00 | 0.98 | 25-28 |
| 020 Reforma- Río Támesis | 16 / 17 | 0.00 | 0.67 | 13-17 |
| 010 Reforma - Ramírez | 1 / 24 | 0.64 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.57 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 11 / 13 | 0.00 | 0.22 | 9-13 |
| 085 Rosas Moreno - Sullivan | 11 / 14 | 0.00 | 0.15 | 10-14 |
| 048 Independencia - Azueta | 5 / 8 | 0.01 | 0.14 | 3-7 |
| 026 Reforma - Versalles | 7 / 11 | 0.01 | 0.07 | 4-9 |
| 003 Reforma - Insurgentes | 5 / 25 | 0.04 | 0.00 | 2-8 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 029 (28/28) a 010 (1/24)
2. Llevar **5 bicis** de 113 (15/15) a 086 (1/14)
3. Llevar **8 bicis** de 020 (16/17) a 003 (5/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1922 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

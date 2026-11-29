# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 06:57 (hora de Ciudad de México).

## Último pronóstico: 29/11 06:57 a 07:57

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.6 °C** · lluvia 0.1 mm/h · viento 2 km/h · día fin de semana

El clima multiplica los **retiros por 0.53** y las **devoluciones por 0.59** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.901 | 0.896 |
| lluvia previa | llovió en las 3 h previas | 0.743 | 0.789 |
| temperatura | más frío (−3 a −1 °C) | 0.843 | 0.875 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 020 Reforma- Río Támesis | 0 / 23 | 1.00 | 0.00 | 0-0 |
| 012 Río Lerma - Villalongín | 0 / 10 | 0.99 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 31 / 32 | 0.00 | 0.86 | 29-32 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.55 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.53 | 8-11 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.49 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 28 / 30 | 0.00 | 0.08 | 26-29 |
| 029 Reforma - Bucareli | 4 / 34 | 0.07 | 0.00 | 1-7 |
| 113 General Prim-Versalles | 11 / 15 | 0.00 | 0.05 | 10-14 |
| 260 Av. Juárez-Balderas | 18 / 21 | 0.00 | 0.03 | 15-19 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 270 (31/32) a 041 (1/30)
2. Llevar **5 bicis** de 048 (10/11) a 085 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

870 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.110 | 0.035 |
| Sin resincronizar | 0.236 | 0.082 |
| Persistencia | 0.238 | 0.059 |
| Persistencia 0/1 | 0.238 | 0.059 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

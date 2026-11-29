# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/11/2026 06:43 (hora de Ciudad de México).

## Último pronóstico: 29/11 06:43 a 07:43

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
| 012 Río Lerma - Villalongín | 0 / 10 | 0.99 | 0.00 | 0-2 |
| 270 De la República-Ponciano Arr | 31 / 32 | 0.00 | 0.94 | 30-32 |
| 048 Independencia - Azueta | 10 / 11 | 0.00 | 0.50 | 9-11 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.41 | 0.00 | 0-4 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.38 | 0.00 | 0-5 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.16 | 17-20 |
| 098 Emilio Dondé-Av. Balderas | 28 / 30 | 0.00 | 0.09 | 26-29 |
| 119 Turín-Abraham González | 26 / 29 | 0.00 | 0.06 | 24-28 |
| 113 General Prim-Versalles | 11 / 15 | 0.00 | 0.05 | 10-14 |

### Plan recomendado del camión

1. Llevar **15 bicis** de 270 (31/32) a 041 (1/30)
2. Llevar **5 bicis** de 048 (10/11) a 085 (1/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

869 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

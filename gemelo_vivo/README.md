# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 15:07 (hora de Ciudad de México).

## Último pronóstico: 12/12 15:07 a 16:07

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · lluvia 0.1 mm/h · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.82** y las **devoluciones por 0.85** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.901 | 0.896 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.98 | 13-17 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.94 | 0.00 | 1-8 |
| 041 Reforma - Av. de la Repúblic | 1 / 29 | 0.83 | 0.00 | 0-7 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.71 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.70 | 0.00 | 0-6 |
| 260 Av. Juárez-Balderas | 19 / 21 | 0.00 | 0.69 | 15-21 |
| 048 Independencia - Azueta | 8 / 10 | 0.02 | 0.59 | 4-10 |
| 026 Reforma - Versalles | 13 / 15 | 0.00 | 0.58 | 10-15 |
| 086 Sullivan-Insurgentes | 2 / 15 | 0.46 | 0.03 | 1-10 |
| 117 Londres-Nápoles | 2 / 31 | 0.43 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 260 (19/21) a 041 (1/29)
2. Llevar **6 bicis** de 008 (17/17) a 012 (1/14)
3. Llevar **6 bicis** de 026 (13/15) a 118 (0/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1823 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

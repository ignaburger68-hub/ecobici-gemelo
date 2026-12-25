# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 16:20 (hora de Ciudad de México).

## Último pronóstico: 25/12 16:20 a 17:20

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · lluvia 0.1 mm/h · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.88** y las **devoluciones por 0.91** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.945 | 0.967 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 041 Reforma - Av. de la Repúblic | 0 / 30 | 0.99 | 0.00 | 0-4 |
| 026 Reforma - Versalles | 0 / 14 | 0.99 | 0.00 | 0-4 |
| 114 Lucerna-Abraham González | 0 / 23 | 0.98 | 0.00 | 0-3 |
| 270 De la República-Ponciano Arr | 30 / 31 | 0.00 | 0.56 | 24-31 |
| 117 Londres-Nápoles | 3 / 29 | 0.55 | 0.00 | 0-5 |
| 010 Reforma - Ramírez | 3 / 25 | 0.51 | 0.00 | 0-5 |
| 107-108 Tolsa-Balderas | 2 / 54 | 0.51 | 0.00 | 0-6 |
| 116 Londres-Roma | 3 / 22 | 0.41 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 3 / 14 | 0.33 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 9 / 12 | 0.01 | 0.22 | 5-11 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 270 (30/31) a 041 (0/30)
2. Llevar **7 bicis** de 555 (29/34) a 026 (0/14)
3. Llevar **4 bicis** de 085 (9/12) a 114 (0/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2753 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.088 | 0.048 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.172 | 0.093 |
| Persistencia 0/1 | 0.172 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

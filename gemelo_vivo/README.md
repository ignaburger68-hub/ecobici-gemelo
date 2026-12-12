# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 14:10 (hora de Ciudad de México).

## Último pronóstico: 12/12 14:10 a 15:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.7 °C** · lluvia 0.1 mm/h · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.85** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.901 | 0.896 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.98 | 5-11 |
| 085 Rosas Moreno - Sullivan | 0 / 14 | 0.97 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 14 / 15 | 0.00 | 0.78 | 10-15 |
| 026 Reforma - Versalles | 14 / 15 | 0.00 | 0.68 | 9-15 |
| 041 Reforma - Av. de la Repúblic | 2 / 31 | 0.67 | 0.00 | 0-7 |
| 115 Roma-Dinamarca | 3 / 26 | 0.39 | 0.00 | 0-7 |
| 086 Sullivan-Insurgentes | 3 / 16 | 0.36 | 0.01 | 0-10 |
| 118 Liverpool-Dinamarca | 4 / 18 | 0.27 | 0.00 | 0-7 |
| 114 Lucerna-Abraham González | 3 / 23 | 0.25 | 0.00 | 1-7 |
| 117 Londres-Nápoles | 3 / 31 | 0.25 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 048 (11/11) a 041 (2/31)
2. Llevar **7 bicis** de 113 (14/15) a 085 (0/14)
3. Llevar **6 bicis** de 026 (14/15) a 115 (3/26)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1819 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

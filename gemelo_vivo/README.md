# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 14:24 (hora de Ciudad de México).

## Último pronóstico: 12/12 14:24 a 15:24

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
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.98 | 10-15 |
| 115 Roma-Dinamarca | 0 / 26 | 0.98 | 0.00 | 0-5 |
| 041 Reforma - Av. de la Repúblic | 1 / 30 | 0.88 | 0.00 | 0-5 |
| 118 Liverpool-Dinamarca | 1 / 18 | 0.81 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 16 | 0.76 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.68 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 8 / 10 | 0.06 | 0.57 | 2-10 |
| 026 Reforma - Versalles | 13 / 15 | 0.00 | 0.40 | 8-15 |
| 020 Reforma- Río Támesis | 4 / 23 | 0.34 | 0.00 | 0-7 |
| 117 Londres-Nápoles | 3 / 31 | 0.30 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (15/15) a 041 (1/30)
2. Llevar **7 bicis** de 026 (13/15) a 115 (0/26)
3. Llevar **4 bicis** de 048 (8/10) a 086 (1/16)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1820 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

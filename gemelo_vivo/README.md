# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 13:27 (hora de Ciudad de México).

## Último pronóstico: 12/12 13:27 a 14:27

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.2 °C** · lluvia 0.2 mm/h · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.85** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.901 | 0.896 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 8 / 8 | 0.03 | 0.98 | 3-8 |
| 008 Reforma - General Prim | 15 / 16 | 0.00 | 0.72 | 11-16 |
| 115 Roma-Dinamarca | 2 / 25 | 0.60 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 2 / 15 | 0.51 | 0.00 | 0-5 |
| 117 Londres-Nápoles | 2 / 31 | 0.50 | 0.00 | 0-7 |
| 450 Ramos Arizpe- Av México Teno | 2 / 30 | 0.47 | 0.00 | 0-6 |
| 026 Reforma - Versalles | 12 / 14 | 0.00 | 0.41 | 7-14 |
| 112 Av. Morelos-Abraham González | 4 / 22 | 0.17 | 0.00 | 1-9 |
| 113 General Prim-Versalles | 11 / 15 | 0.00 | 0.15 | 8-14 |
| 118 Liverpool-Dinamarca | 5 / 18 | 0.15 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **4 bicis** de 048 (8/8) a 115 (2/25)
2. Llevar **7 bicis** de 008 (15/16) a 085 (2/15)
3. Llevar **4 bicis** de 026 (12/14) a 117 (2/31)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1816 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

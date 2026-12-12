# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 13:13 (hora de Ciudad de México).

## Último pronóstico: 12/12 13:13 a 14:13

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.2 °C** · lluvia 0.2 mm/h · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.82** y las **devoluciones por 0.85** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.901 | 0.896 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 085 Rosas Moreno - Sullivan | 1 / 15 | 0.81 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 15 / 16 | 0.00 | 0.71 | 11-16 |
| 020 Reforma- Río Támesis | 2 / 23 | 0.64 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 7 / 8 | 0.06 | 0.64 | 2-8 |
| 026 Reforma - Versalles | 13 / 14 | 0.00 | 0.64 | 6-14 |
| 086 Sullivan-Insurgentes | 3 / 15 | 0.60 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 2 / 30 | 0.48 | 0.00 | 0-6 |
| 115 Roma-Dinamarca | 4 / 25 | 0.35 | 0.00 | 0-7 |
| 256 Gómez Farías-Sadi Carnot | 3 / 19 | 0.27 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 7 / 30 | 0.21 | 0.00 | 1-14 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 008 (15/16) a 086 (3/15)
2. Llevar **5 bicis** de 026 (13/14) a 085 (1/15)
3. Llevar **3 bicis** de 048 (7/8) a 020 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1815 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 12:59 (hora de Ciudad de México).

## Último pronóstico: 12/12 12:59 a 13:59

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.3 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.92** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.97 | 12-17 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.79 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 13 / 14 | 0.00 | 0.74 | 7-14 |
| 020 Reforma- Río Támesis | 2 / 23 | 0.61 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 6 / 8 | 0.05 | 0.57 | 2-8 |
| 256 Gómez Farías-Sadi Carnot | 2 / 19 | 0.48 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 2 / 30 | 0.46 | 0.00 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 6 / 30 | 0.25 | 0.00 | 2-16 |
| 085 Rosas Moreno - Sullivan | 4 / 15 | 0.23 | 0.00 | 0-7 |
| 112 Av. Morelos-Abraham González | 3 / 22 | 0.19 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 008 (17/17) a 086 (1/15)
2. Llevar **6 bicis** de 026 (13/14) a 020 (2/23)
3. Llevar **3 bicis** de 048 (6/8) a 450 (2/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1814 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

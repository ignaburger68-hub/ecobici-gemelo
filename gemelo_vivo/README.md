# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 12:44 (hora de Ciudad de México).

## Último pronóstico: 12/12 12:44 a 13:44

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.3 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.94** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 0 / 15 | 0.99 | 0.00 | 0-4 |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.97 | 12-17 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.96 | 8-14 |
| 048 Independencia - Azueta | 7 / 8 | 0.03 | 0.76 | 3-8 |
| 020 Reforma- Río Támesis | 2 / 23 | 0.73 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 13 / 15 | 0.00 | 0.39 | 10-15 |
| 041 Reforma - Av. de la Repúblic | 6 / 30 | 0.38 | 0.00 | 1-13 |
| 256 Gómez Farías-Sadi Carnot | 3 / 19 | 0.30 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 3 / 30 | 0.25 | 0.00 | 1-7 |
| 117 Londres-Nápoles | 5 / 31 | 0.22 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 026 (14/14) a 086 (0/15)
2. Llevar **9 bicis** de 008 (17/17) a 020 (2/23)
3. Llevar **4 bicis** de 048 (7/8) a 041 (6/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1813 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

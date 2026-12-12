# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 15:35 (hora de Ciudad de México).

## Último pronóstico: 12/12 15:35 a 16:35

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.5 °C** · lluvia 0.1 mm/h · viento 7 km/h · día fin de semana

El clima multiplica los **retiros por 0.82** y las **devoluciones por 0.85** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | ligera (<1 mm/h) | 0.901 | 0.896 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 17 / 17 | 0.00 | 0.99 | 14-17 |
| 026 Reforma - Versalles | 15 / 15 | 0.00 | 0.98 | 11-15 |
| 041 Reforma - Av. de la Repúblic | 0 / 29 | 0.97 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 0 / 15 | 0.96 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 0 / 18 | 0.94 | 0.00 | 0-6 |
| 012 Río Lerma - Villalongín | 1 / 13 | 0.73 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 15 | 0.68 | 0.01 | 0-9 |
| 115 Roma-Dinamarca | 2 / 25 | 0.56 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 12 / 14 | 0.00 | 0.52 | 7-14 |
| 450 Ramos Arizpe- Av México Teno | 2 / 30 | 0.48 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 008 (17/17) a 041 (0/29)
2. Llevar **7 bicis** de 026 (15/15) a 085 (0/15)
3. Llevar **11 bicis** de 119 (20/27) a 115 (2/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1825 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

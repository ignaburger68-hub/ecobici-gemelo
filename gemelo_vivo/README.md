# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 17:10 (hora de Ciudad de México).

## Último pronóstico: 26/12 17:10 a 18:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.2 °C** · sin lluvia · viento 8 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.98 | 11-15 |
| 008 Reforma - General Prim | 1 / 16 | 0.78 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 2 / 30 | 0.74 | 0.00 | 0-3 |
| 115 Roma-Dinamarca | 1 / 23 | 0.71 | 0.00 | 0-6 |
| 020 Reforma- Río Támesis | 21 / 22 | 0.00 | 0.70 | 16-22 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.57 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 9 / 14 | 0.00 | 0.28 | 5-14 |
| 041 Reforma - Av. de la Repúblic | 5 / 31 | 0.23 | 0.00 | 0-8 |
| 048 Independencia - Azueta | 7 / 11 | 0.02 | 0.20 | 3-10 |
| 114 Lucerna-Abraham González | 3 / 23 | 0.17 | 0.00 | 1-8 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 113 (15/15) a 450 (2/30)
2. Llevar **8 bicis** de 020 (21/22) a 008 (1/16)
3. Llevar **4 bicis** de 086 (9/14) a 115 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2827 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

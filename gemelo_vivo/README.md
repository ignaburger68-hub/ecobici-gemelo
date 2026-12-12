# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 12:16 (hora de Ciudad de México).

## Último pronóstico: 12/12 12:16 a 13:16

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.3 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.95** y las **devoluciones por 0.99** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.97 | 11-15 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.96 | 7-14 |
| 010 Reforma - Ramírez | 27 / 27 | 0.00 | 0.94 | 19-27 |
| 008 Reforma - General Prim | 16 / 17 | 0.00 | 0.68 | 11-17 |
| 098 Emilio Dondé-Av. Balderas | 1 / 29 | 0.65 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 5 / 7 | 0.07 | 0.57 | 2-7 |
| 086 Sullivan-Insurgentes | 2 / 14 | 0.53 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 5 / 30 | 0.48 | 0.00 | 1-13 |
| 450 Ramos Arizpe- Av México Teno | 2 / 29 | 0.47 | 0.00 | 0-5 |
| 020 Reforma- Río Támesis | 4 / 23 | 0.42 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **7 bicis** de 026 (14/14) a 041 (5/30)
2. Llevar **11 bicis** de 010 (27/27) a 098 (1/29)
3. Llevar **6 bicis** de 113 (15/15) a 086 (2/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1811 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

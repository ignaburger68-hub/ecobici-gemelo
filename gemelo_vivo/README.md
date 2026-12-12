# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 11:47 (hora de Ciudad de México).

## Último pronóstico: 12/12 11:47 a 12:47

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.3 °C** · sin lluvia · viento 6 km/h · día fin de semana

El clima multiplica los **retiros por 0.97** y las **devoluciones por 1.01** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | más cálido (1 a 3 °C) | 1.039 | 1.054 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 008 Reforma - General Prim | 16 / 16 | 0.00 | 0.99 | 11-16 |
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.98 | 11-15 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.98 | 9-14 |
| 010 Reforma - Ramírez | 26 / 27 | 0.00 | 0.76 | 20-27 |
| 450 Ramos Arizpe- Av México Teno | 2 / 29 | 0.37 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 5 / 30 | 0.29 | 0.00 | 1-15 |
| 086 Sullivan-Insurgentes | 3 / 15 | 0.26 | 0.00 | 1-8 |
| 119 Turín-Abraham González | 23 / 27 | 0.00 | 0.24 | 20-27 |
| 020 Reforma- Río Támesis | 5 / 23 | 0.20 | 0.00 | 1-11 |
| 118 Liverpool-Dinamarca | 14 / 17 | 0.00 | 0.19 | 11-16 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 026 (14/14) a 041 (5/30)
2. Llevar **8 bicis** de 008 (16/16) a 450 (2/29)
3. Llevar **8 bicis** de 010 (26/27) a 020 (5/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1809 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

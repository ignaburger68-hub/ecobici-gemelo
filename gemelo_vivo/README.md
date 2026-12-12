# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 12/12/2026 11:33 (hora de Ciudad de México).

## Último pronóstico: 12/12 11:33 a 12:33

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
| 113 General Prim-Versalles | 15 / 15 | 0.00 | 0.98 | 11-15 |
| 026 Reforma - Versalles | 14 / 14 | 0.00 | 0.97 | 9-14 |
| 010 Reforma - Ramírez | 26 / 27 | 0.00 | 0.78 | 21-27 |
| 008 Reforma - General Prim | 16 / 17 | 0.00 | 0.76 | 12-17 |
| 086 Sullivan-Insurgentes | 1 / 14 | 0.71 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 16 / 18 | 0.00 | 0.36 | 13-18 |
| 041 Reforma - Av. de la Repúblic | 5 / 30 | 0.26 | 0.00 | 2-17 |
| 031 Hamburgo - Insurgentes | 4 / 37 | 0.19 | 0.00 | 1-9 |
| 450 Ramos Arizpe- Av México Teno | 3 / 29 | 0.19 | 0.00 | 1-6 |
| 020 Reforma- Río Támesis | 5 / 23 | 0.18 | 0.00 | 1-12 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 026 (14/14) a 086 (1/14)
2. Llevar **8 bicis** de 010 (26/27) a 041 (5/30)
3. Llevar **6 bicis** de 113 (15/15) a 020 (5/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1808 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

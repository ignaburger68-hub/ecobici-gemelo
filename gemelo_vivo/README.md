# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 19:41 (hora de Ciudad de México).

## Último pronóstico: 25/12 19:41 a 20:41

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.1 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.88** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 114 Lucerna-Abraham González | 0 / 23 | 0.98 | 0.00 | 0-2 |
| 107-108 Tolsa-Balderas | 0 / 53 | 0.98 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 1 / 14 | 0.78 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 3 / 28 | 0.61 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 10 / 12 | 0.00 | 0.43 | 8-12 |
| 113 General Prim-Versalles | 2 / 14 | 0.32 | 0.00 | 0-5 |
| 008 Reforma - General Prim | 3 / 16 | 0.26 | 0.00 | 0-4 |
| 020 Reforma- Río Támesis | 3 / 21 | 0.23 | 0.00 | 0-6 |
| 041 Reforma - Av. de la Repúblic | 3 / 30 | 0.14 | 0.00 | 1-8 |
| 010 Reforma - Ramírez | 4 / 25 | 0.14 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 085 (10/12) a 107-108 (0/53)
2. Llevar **8 bicis** de 263 (17/27) a 114 (0/23)
3. Llevar **11 bicis** de 255 (26/34) a 450 (3/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2767 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.088 | 0.048 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.172 | 0.092 |
| Persistencia 0/1 | 0.172 | 0.092 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

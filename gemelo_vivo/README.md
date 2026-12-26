# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 25/12/2026 19:56 (hora de Ciudad de México).

## Último pronóstico: 25/12 19:56 a 20:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.1 °C** · sin lluvia · viento 6 km/h · día hábil

El clima multiplica los **retiros por 0.83** y las **devoluciones por 0.86** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 107-108 Tolsa-Balderas | 0 / 53 | 0.99 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 1 / 13 | 0.70 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 1 / 23 | 0.60 | 0.00 | 0-3 |
| 041 Reforma - Av. de la Repúblic | 2 / 30 | 0.35 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 2 / 14 | 0.30 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 5 / 29 | 0.28 | 0.00 | 0-6 |
| 085 Rosas Moreno - Sullivan | 9 / 12 | 0.00 | 0.23 | 6-12 |
| 048 Independencia - Azueta | 2 / 9 | 0.22 | 0.00 | 1-5 |
| 260 Av. Juárez-Balderas | 15 / 20 | 0.00 | 0.19 | 13-20 |
| 008 Reforma - General Prim | 3 / 16 | 0.18 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 260 (15/20) a 107-108 (0/53)
2. Llevar **5 bicis** de 085 (9/12) a 026 (1/13)
3. Llevar **6 bicis** de 255 (26/34) a 114 (1/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2768 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.088 | 0.048 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.171 | 0.092 |
| Persistencia 0/1 | 0.171 | 0.092 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

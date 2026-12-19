# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 19/12/2026 13:00 (hora de Ciudad de México).

## Último pronóstico: 19/12 13:00 a 14:00

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.1 °C** · sin lluvia · viento 5 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 5-10 km/h | 0.930 | 0.955 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 13 / 13 | 0.00 | 0.99 | 10-13 |
| 112 Av. Morelos-Abraham González | 0 / 23 | 0.96 | 0.00 | 0-6 |
| 010 Reforma - Ramírez | 1 / 25 | 0.76 | 0.00 | 0-7 |
| 450 Ramos Arizpe- Av México Teno | 27 / 29 | 0.00 | 0.71 | 24-29 |
| 098 Emilio Dondé-Av. Balderas | 26 / 28 | 0.00 | 0.70 | 24-28 |
| 119 Turín-Abraham González | 26 / 28 | 0.00 | 0.66 | 23-28 |
| 117 Londres-Nápoles | 26 / 28 | 0.00 | 0.63 | 23-28 |
| 048 Independencia - Azueta | 2 / 10 | 0.43 | 0.02 | 0-6 |
| 031 Hamburgo - Insurgentes | 28 / 32 | 0.00 | 0.41 | 24-32 |
| 260 Av. Juárez-Balderas | 16 / 20 | 0.00 | 0.39 | 12-20 |

### Plan recomendado del camión

1. Llevar **8 bicis** de 113 (13/13) a 010 (1/25)
2. Llevar **12 bicis** de 098 (26/28) a 112 (0/23)
3. Llevar **12 bicis** de 119 (26/28) a 107-108 (4/57)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2313 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

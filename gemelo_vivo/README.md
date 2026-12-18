# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 16:47 (hora de Ciudad de México).

## Último pronóstico: 18/12 16:47 a 17:47

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**23.1 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.99 | 19-20 |
| 263 Sadi Carnot - Gómez Farias | 0 / 29 | 0.95 | 0.00 | 1-9 |
| 031 Hamburgo - Insurgentes | 32 / 32 | 0.00 | 0.95 | 20-31 |
| 086 Sullivan-Insurgentes | 12 / 16 | 0.00 | 0.92 | 12-16 |
| 098 Emilio Dondé-Av. Balderas | 27 / 28 | 0.00 | 0.91 | 24-28 |
| 450 Ramos Arizpe- Av México Teno | 26 / 28 | 0.00 | 0.84 | 24-28 |
| 026 Reforma - Versalles | 2 / 12 | 0.65 | 0.01 | 0-7 |
| 041 Reforma - Av. de la Repúblic | 2 / 28 | 0.65 | 0.00 | 1-10 |
| 008 Reforma - General Prim | 2 / 14 | 0.60 | 0.01 | 0-7 |
| 048 Independencia - Azueta | 7 / 10 | 0.06 | 0.59 | 4-10 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 260 (19/20) a 041 (2/28)
2. Llevar **11 bicis** de 086 (12/16) a 115 (4/23)
3. Llevar **11 bicis** de 450 (26/28) a 010 (4/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2257 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.192 | 0.107 |
| Persistencia | 0.189 | 0.096 |
| Persistencia 0/1 | 0.189 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

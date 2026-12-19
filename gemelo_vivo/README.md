# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 19:11 (hora de Ciudad de México).

## Último pronóstico: 18/12 19:11 a 20:11

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.6 °C** · sin lluvia · viento 14 km/h · día hábil

El clima multiplica los **retiros por 0.86** y las **devoluciones por 0.91** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 10-15 km/h | 0.862 | 0.898 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 30 / 31 | 0.00 | 1.00 | 29-31 |
| 270 De la República-Ponciano Arr | 29 / 30 | 0.00 | 0.99 | 28-30 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 7-10 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.99 | 17-20 |
| 031 Hamburgo - Insurgentes | 31 / 31 | 0.00 | 0.99 | 21-30 |
| 086 Sullivan-Insurgentes | 14 / 15 | 0.00 | 0.98 | 10-15 |
| 450 Ramos Arizpe- Av México Teno | 26 / 28 | 0.00 | 0.94 | 25-28 |
| 113 General Prim-Versalles | 1 / 10 | 0.93 | 0.02 | 0-6 |
| 115 Roma-Dinamarca | 2 / 21 | 0.87 | 0.00 | 0-6 |
| 118 Liverpool-Dinamarca | 2 / 17 | 0.81 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 029 (30/31) a 115 (2/21)
2. Llevar **14 bicis** de 270 (29/30) a 118 (2/17)
3. Llevar **8 bicis** de 260 (19/20) a 113 (1/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2267 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

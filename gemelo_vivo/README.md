# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 18/12/2026 19:25 (hora de Ciudad de México).

## Último pronóstico: 18/12 19:25 a 20:25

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
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 17-20 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 1.00 | 24-28 |
| 029 Reforma - Bucareli | 31 / 31 | 0.00 | 1.00 | 27-31 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 6-10 |
| 115 Roma-Dinamarca | 0 / 22 | 0.99 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 28 / 30 | 0.00 | 0.98 | 27-30 |
| 113 General Prim-Versalles | 0 / 10 | 0.98 | 0.03 | 0-6 |
| 020 Reforma- Río Támesis | 17 / 17 | 0.00 | 0.96 | 9-17 |
| 086 Sullivan-Insurgentes | 11 / 13 | 0.01 | 0.80 | 7-13 |
| 118 Liverpool-Dinamarca | 2 / 18 | 0.76 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 029 (31/31) a 115 (0/22)
2. Llevar **14 bicis** de 270 (28/30) a 118 (2/18)
3. Llevar **8 bicis** de 260 (20/20) a 113 (0/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2268 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.192 | 0.107 |
| Persistencia | 0.189 | 0.097 |
| Persistencia 0/1 | 0.189 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

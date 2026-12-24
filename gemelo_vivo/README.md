# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 20:10 (hora de Ciudad de México).

## Último pronóstico: 23/12 20:10 a 21:10

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.99 | 13-16 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.98 | 8-11 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.95 | 17-21 |
| 029 Reforma - Bucareli | 33 / 34 | 0.00 | 0.83 | 30-34 |
| 450 Ramos Arizpe- Av México Teno | 2 / 27 | 0.73 | 0.00 | 0-7 |
| 020 Reforma- Río Támesis | 20 / 22 | 0.00 | 0.60 | 16-22 |
| 003 Reforma - Insurgentes | 27 / 29 | 0.00 | 0.55 | 21-29 |
| 118 Liverpool-Dinamarca | 18 / 19 | 0.00 | 0.50 | 13-19 |
| 026 Reforma - Versalles | 4 / 15 | 0.37 | 0.00 | 0-6 |
| 270 De la República-Ponciano Arr | 25 / 32 | 0.00 | 0.37 | 25-32 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 086 (16/16) a 450 (2/27)
2. Llevar **14 bicis** de 260 (20/21) a 555 (6/35)
3. Llevar **8 bicis** de 029 (33/34) a 026 (4/15)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2627 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.090 | 0.049 |
| Sin resincronizar | 0.184 | 0.108 |
| Persistencia | 0.180 | 0.095 |
| Persistencia 0/1 | 0.180 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

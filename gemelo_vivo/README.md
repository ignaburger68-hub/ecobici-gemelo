# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 09:05 (hora de Ciudad de México).

## Último pronóstico: 16/12 09:05 a 10:05

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 263 Sadi Carnot - Gómez Farias | 0 / 28 | 1.00 | 0.00 | 0-1 |
| 259 Tómas Alva Edison-Ponciano A | 0 / 27 | 1.00 | 0.00 | 0-2 |
| 555 Ribera de San Cosme - Insurg | 0 / 34 | 1.00 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 10 / 10 | 0.00 | 1.00 | 6-10 |
| 086 Sullivan-Insurgentes | 0 / 13 | 1.00 | 0.00 | 0-2 |
| 020 Reforma- Río Támesis | 0 / 17 | 0.99 | 0.00 | 0-5 |
| 270 De la República-Ponciano Arr | 1 / 30 | 0.99 | 0.00 | 0-2 |
| 107-108 Tolsa-Balderas | 2 / 57 | 0.99 | 0.00 | 0-2 |
| 085 Rosas Moreno - Sullivan | 0 / 10 | 0.99 | 0.01 | 0-5 |
| 260 Av. Juárez-Balderas | 0 / 20 | 0.99 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 113 (10/10) a 107-108 (2/57)
2. Llevar **12 bicis** de 114 (14/20) a 086 (0/13)
3. Llevar **12 bicis** de 117 (12/31) a 555 (0/34)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2081 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.103 |
| Persistencia | 0.198 | 0.093 |
| Persistencia 0/1 | 0.198 | 0.093 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 22:14 (hora de Ciudad de México).

## Último pronóstico: 03/12 22:14 a 23:14

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**12.2 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 107-108 Tolsa-Balderas | 6 / 6 | 0.02 | 0.99 | 3-6 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.99 | 27-30 |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 0.99 | 29-31 |
| 112 Av. Morelos-Abraham González | 20 / 20 | 0.00 | 0.98 | 17-20 |
| 116 Londres-Roma | 19 / 19 | 0.00 | 0.98 | 12-19 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.97 | 6-11 |
| 270 De la República-Ponciano Arr | 29 / 29 | 0.00 | 0.95 | 24-29 |
| 113 General Prim-Versalles | 1 / 12 | 0.85 | 0.00 | 0-3 |
| 555 Ribera de San Cosme - Insurg | 33 / 34 | 0.00 | 0.85 | 28-34 |
| 010 Reforma - Ramírez | 2 / 23 | 0.83 | 0.00 | 0-2 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (33/34) a 010 (2/23)
2. Llevar **5 bicis** de 107-108 (6/6) a 113 (1/12)
3. Llevar **14 bicis** de 098 (30/30) a 118 (1/19)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1218 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.104 | 0.043 |
| Sin resincronizar | 0.223 | 0.092 |
| Persistencia | 0.227 | 0.076 |
| Persistencia 0/1 | 0.227 | 0.076 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

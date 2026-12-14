# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 17:50 (hora de Ciudad de México).

## Último pronóstico: 14/12 17:49 a 18:49

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.6 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 1.00 | 30-33 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 19-20 |
| 450 Ramos Arizpe- Av México Teno | 30 / 30 | 0.00 | 1.00 | 29-30 |
| 048 Independencia - Azueta | 7 / 7 | 0.06 | 0.99 | 3-7 |
| 086 Sullivan-Insurgentes | 14 / 14 | 0.02 | 0.99 | 5-14 |
| 270 De la República-Ponciano Arr | 32 / 32 | 0.00 | 0.99 | 28-32 |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 0.99 | 27-32 |
| 008 Reforma - General Prim | 0 / 17 | 0.96 | 0.00 | 0-7 |
| 085 Rosas Moreno - Sullivan | 0 / 12 | 0.96 | 0.04 | 0-8 |
| 259 Tómas Alva Edison-Ponciano A | 26 / 27 | 0.00 | 0.95 | 25-27 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 555 (33/33) a 115 (2/22)
2. Llevar **13 bicis** de 260 (20/20) a 008 (0/17)
3. Llevar **14 bicis** de 450 (30/30) a 010 (3/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1976 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.097 |
| Persistencia | 0.200 | 0.088 |
| Persistencia 0/1 | 0.200 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

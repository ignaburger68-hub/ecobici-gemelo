# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 14/12/2026 17:21 (hora de Ciudad de México).

## Último pronóstico: 14/12 17:21 a 18:21

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.8 °C** · sin lluvia · viento 7 km/h · día hábil

El clima multiplica los **retiros por 0.90** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 1.00 | 17-20 |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 1.00 | 25-32 |
| 048 Independencia - Azueta | 7 / 7 | 0.02 | 1.00 | 3-7 |
| 086 Sullivan-Insurgentes | 13 / 14 | 0.00 | 0.99 | 9-14 |
| 450 Ramos Arizpe- Av México Teno | 29 / 30 | 0.00 | 0.96 | 27-30 |
| 555 Ribera de San Cosme - Insurg | 30 / 33 | 0.00 | 0.94 | 27-33 |
| 010 Reforma - Ramírez | 1 / 23 | 0.90 | 0.00 | 0-6 |
| 098 Emilio Dondé-Av. Balderas | 28 / 29 | 0.00 | 0.89 | 25-29 |
| 112 Av. Morelos-Abraham González | 20 / 21 | 0.00 | 0.83 | 16-21 |
| 116 Londres-Roma | 19 / 23 | 0.00 | 0.81 | 16-23 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 260 (20/20) a 010 (1/23)
2. Llevar **14 bicis** de 029 (32/32) a 115 (2/22)
3. Llevar **20 bicis** de 555 (30/33) a 107-108 (14/53)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1974 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.098 | 0.047 |
| Sin resincronizar | 0.202 | 0.097 |
| Persistencia | 0.201 | 0.088 |
| Persistencia 0/1 | 0.201 | 0.088 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

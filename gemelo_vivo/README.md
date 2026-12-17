# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 18:37 (hora de Ciudad de México).

## Último pronóstico: 16/12 18:37 a 19:37

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.4 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 1.00 | 31-33 |
| 555 Ribera de San Cosme - Insurg | 34 / 34 | 0.00 | 1.00 | 32-34 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 1.00 | 20-21 |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 1.00 | 8-10 |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.99 | 9-19 |
| 003 Reforma - Insurgentes | 28 / 28 | 0.00 | 0.99 | 19-28 |
| 450 Ramos Arizpe- Av México Teno | 24 / 27 | 0.00 | 0.99 | 24-27 |
| 086 Sullivan-Insurgentes | 16 / 16 | 0.00 | 0.99 | 13-16 |
| 259 Tómas Alva Edison-Ponciano A | 23 / 25 | 0.00 | 0.92 | 22-25 |
| 270 De la República-Ponciano Arr | 20 / 30 | 0.00 | 0.86 | 27-30 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 555 (34/34) a 115 (3/22)
2. Llevar **18 bicis** de 029 (33/33) a 117 (10/30)
3. Llevar **10 bicis** de 260 (21/21) a 113 (2/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2121 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.104 |
| Persistencia | 0.197 | 0.094 |
| Persistencia 0/1 | 0.197 | 0.094 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 18:39 (hora de Ciudad de México).

## Último pronóstico: 22/12 18:39 a 19:39

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 270 De la República-Ponciano Arr | 28 / 28 | 0.00 | 1.00 | 26-28 |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 1.00 | 29-31 |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 1.00 | 31-33 |
| 029 Reforma - Bucareli | 31 / 32 | 0.00 | 1.00 | 30-32 |
| 086 Sullivan-Insurgentes | 15 / 16 | 0.00 | 0.98 | 12-16 |
| 048 Independencia - Azueta | 7 / 9 | 0.00 | 0.97 | 7-9 |
| 031 Hamburgo - Insurgentes | 35 / 35 | 0.00 | 0.97 | 26-34 |
| 260 Av. Juárez-Balderas | 17 / 21 | 0.00 | 0.96 | 20-21 |
| 113 General Prim-Versalles | 1 / 13 | 0.93 | 0.00 | 0-4 |
| 259 Tómas Alva Edison-Ponciano A | 25 / 26 | 0.00 | 0.93 | 22-26 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 029 (31/32) a 255 (1/33)
2. Llevar **20 bicis** de 555 (33/33) a 107-108 (23/54)
3. Llevar **20 bicis** de 270 (28/28) a 098 (4/29)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2549 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.188 | 0.107 |
| Persistencia | 0.184 | 0.096 |
| Persistencia 0/1 | 0.184 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 18:42 (hora de Ciudad de México).

## Último pronóstico: 23/12 18:42 a 19:42

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.5 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.96** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 1.00 | 28-33 |
| 086 Sullivan-Insurgentes | 16 / 17 | 0.00 | 0.92 | 11-17 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.91 | 0.00 | 0-3 |
| 116 Londres-Roma | 1 / 23 | 0.84 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 6 / 10 | 0.01 | 0.77 | 6-10 |
| 270 De la República-Ponciano Arr | 23 / 31 | 0.00 | 0.76 | 26-31 |
| 260 Av. Juárez-Balderas | 13 / 21 | 0.00 | 0.62 | 16-21 |
| 555 Ribera de San Cosme - Insurg | 19 / 31 | 0.00 | 0.52 | 21-31 |
| 012 Río Lerma - Villalongín | 6 / 15 | 0.35 | 0.00 | 0-7 |
| 450 Ramos Arizpe- Av México Teno | 15 / 31 | 0.00 | 0.29 | 19-31 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 029 (33/33) a 116 (1/23)
2. Llevar **14 bicis** de 270 (23/31) a 118 (1/19)
3. Llevar **10 bicis** de 086 (16/17) a 098 (4/30)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2621 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.049 |
| Sin resincronizar | 0.185 | 0.108 |
| Persistencia | 0.181 | 0.095 |
| Persistencia 0/1 | 0.181 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

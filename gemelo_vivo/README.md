# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 23/12/2026 18:59 (hora de Ciudad de México).

## Último pronóstico: 23/12 18:58 a 19:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**19.5 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.96** y las **devoluciones por 0.98** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 33 / 33 | 0.00 | 1.00 | 29-33 |
| 086 Sullivan-Insurgentes | 17 / 17 | 0.00 | 0.99 | 11-17 |
| 270 De la República-Ponciano Arr | 27 / 31 | 0.00 | 0.86 | 25-31 |
| 260 Av. Juárez-Balderas | 15 / 21 | 0.00 | 0.78 | 16-21 |
| 048 Independencia - Azueta | 3 / 9 | 0.06 | 0.67 | 4-9 |
| 555 Ribera de San Cosme - Insurg | 20 / 31 | 0.00 | 0.52 | 21-31 |
| 012 Río Lerma - Villalongín | 5 / 15 | 0.37 | 0.00 | 0-7 |
| 113 General Prim-Versalles | 6 / 14 | 0.36 | 0.01 | 0-8 |
| 026 Reforma - Versalles | 7 / 13 | 0.03 | 0.34 | 4-12 |
| 450 Ramos Arizpe- Av México Teno | 17 / 31 | 0.00 | 0.33 | 21-31 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 029 (33/33) a 098 (4/30)
2. Llevar **11 bicis** de 086 (17/17) a 112 (3/23)
3. Llevar **16 bicis** de 270 (27/31) a 107-108 (25/54)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2622 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

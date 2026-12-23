# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 22/12/2026 19:22 (hora de Ciudad de México).

## Último pronóstico: 22/12 19:22 a 20:22

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.9 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 555 Ribera de San Cosme - Insurg | 33 / 33 | 0.00 | 0.99 | 26-33 |
| 270 De la República-Ponciano Arr | 27 / 28 | 0.00 | 0.98 | 24-28 |
| 450 Ramos Arizpe- Av México Teno | 31 / 31 | 0.00 | 0.98 | 23-31 |
| 085 Rosas Moreno - Sullivan | 0 / 12 | 0.98 | 0.01 | 0-7 |
| 260 Av. Juárez-Balderas | 19 / 20 | 0.00 | 0.97 | 16-20 |
| 048 Independencia - Azueta | 7 / 9 | 0.00 | 0.93 | 6-9 |
| 118 Liverpool-Dinamarca | 1 / 16 | 0.87 | 0.00 | 0-4 |
| 255 José Rosas Moreno-Guillermo  | 0 / 33 | 0.86 | 0.00 | 1-11 |
| 012 Río Lerma - Villalongín | 1 / 14 | 0.84 | 0.00 | 0-6 |
| 113 General Prim-Versalles | 10 / 13 | 0.02 | 0.42 | 5-13 |

### Plan recomendado del camión

1. Llevar **13 bicis** de 555 (33/33) a 118 (1/16)
2. Llevar **18 bicis** de 270 (27/28) a 255 (0/33)
3. Llevar **10 bicis** de 260 (19/20) a 012 (1/14)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2552 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.091 | 0.050 |
| Sin resincronizar | 0.188 | 0.108 |
| Persistencia | 0.184 | 0.096 |
| Persistencia 0/1 | 0.184 | 0.096 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

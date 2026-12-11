# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 11/12/2026 06:51 (hora de Ciudad de México).

## Último pronóstico: 11/12 06:51 a 07:51

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**8.7 °C** · sin lluvia · viento 1 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 12 / 12 | 0.00 | 0.99 | 8-12 |
| 114 Lucerna-Abraham González | 0 / 22 | 0.99 | 0.00 | 0-2 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 0.98 | 21-27 |
| 086 Sullivan-Insurgentes | 0 / 10 | 0.98 | 0.02 | 0-6 |
| 113 General Prim-Versalles | 0 / 13 | 0.98 | 0.00 | 1-6 |
| 085 Rosas Moreno - Sullivan | 12 / 14 | 0.00 | 0.66 | 9-14 |
| 270 De la República-Ponciano Arr | 25 / 27 | 0.00 | 0.59 | 22-27 |
| 115 Roma-Dinamarca | 1 / 22 | 0.37 | 0.00 | 1-7 |
| 260 Av. Juárez-Balderas | 18 / 20 | 0.00 | 0.35 | 12-18 |
| 041 Reforma - Av. de la Repúblic | 3 / 27 | 0.33 | 0.00 | 0-7 |

### Plan recomendado del camión

1. Llevar **6 bicis** de 012 (12/12) a 086 (0/10)
2. Llevar **7 bicis** de 085 (12/14) a 114 (0/22)
3. Llevar **12 bicis** de 450 (28/28) a 555 (12/28)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1728 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.100 | 0.047 |
| Sin resincronizar | 0.208 | 0.096 |
| Persistencia | 0.205 | 0.087 |
| Persistencia 0/1 | 0.205 | 0.087 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

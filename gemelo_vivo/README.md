# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 06:31 (hora de Ciudad de México).

## Último pronóstico: 04/12 06:31 a 07:31

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.9 °C** · sin lluvia · viento 0 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 0 / 12 | 0.99 | 0.01 | 1-7 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.98 | 6-11 |
| 107-108 Tolsa-Balderas | 5 / 5 | 0.92 | 0.85 | 0-5 |
| 085 Rosas Moreno - Sullivan | 11 / 13 | 0.00 | 0.60 | 7-13 |
| 086 Sullivan-Insurgentes | 6 / 15 | 0.50 | 0.01 | 0-6 |
| 450 Ramos Arizpe- Av México Teno | 29 / 30 | 0.00 | 0.48 | 24-30 |
| 012 Río Lerma - Villalongín | 9 / 13 | 0.00 | 0.41 | 8-13 |
| 270 De la República-Ponciano Arr | 24 / 28 | 0.00 | 0.38 | 21-28 |
| 041 Reforma - Av. de la Repúblic | 3 / 29 | 0.36 | 0.00 | 0-7 |
| 031 Hamburgo - Insurgentes | 2 / 33 | 0.35 | 0.00 | 1-9 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 048 (11/11) a 086 (6/15)
2. Llevar **4 bicis** de 085 (11/13) a 113 (0/12)
3. Llevar **7 bicis** de 270 (24/28) a 256 (7/20)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1225 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.103 | 0.043 |
| Sin resincronizar | 0.222 | 0.092 |
| Persistencia | 0.225 | 0.077 |
| Persistencia 0/1 | 0.225 | 0.077 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

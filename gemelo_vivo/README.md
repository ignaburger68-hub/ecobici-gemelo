# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 08:00 (hora de Ciudad de México).

## Último pronóstico: 29/12 08:00 a 09:00

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.6 °C** · sin lluvia · viento 2 km/h · día hábil

El clima multiplica los **retiros por 0.81** y las **devoluciones por 0.84** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más frío (−3 a −1 °C) | 0.841 | 0.872 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 012 Río Lerma - Villalongín | 0 / 12 | 1.00 | 0.00 | 0-3 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.98 | 26-30 |
| 116 Londres-Roma | 0 / 23 | 0.97 | 0.00 | 0-5 |
| 086 Sullivan-Insurgentes | 1 / 17 | 0.94 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 12 / 12 | 0.02 | 0.92 | 4-11 |
| 260 Av. Juárez-Balderas | 1 / 20 | 0.91 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 3 / 30 | 0.91 | 0.00 | 0-1 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.61 | 0.00 | 0-6 |
| 256 Gómez Farías-Sadi Carnot | 4 / 22 | 0.59 | 0.00 | 0-4 |
| 048 Independencia - Azueta | 2 / 9 | 0.46 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **10 bicis** de 098 (30/30) a 012 (0/12)
2. Llevar **17 bicis** de 107-108 (39/56) a 450 (3/30)
3. Llevar **11 bicis** de 029 (22/28) a 086 (1/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3003 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.086 | 0.047 |
| Sin resincronizar | 0.178 | 0.107 |
| Persistencia | 0.168 | 0.091 |
| Persistencia 0/1 | 0.168 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

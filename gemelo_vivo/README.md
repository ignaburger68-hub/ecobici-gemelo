# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 29/12/2026 07:46 (hora de Ciudad de México).

## Último pronóstico: 29/12 07:46 a 08:46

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
| 086 Sullivan-Insurgentes | 0 / 16 | 0.99 | 0.00 | 0-2 |
| 116 Londres-Roma | 0 / 23 | 0.97 | 0.00 | 0-5 |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.96 | 25-30 |
| 260 Av. Juárez-Balderas | 3 / 20 | 0.84 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 1 / 9 | 0.80 | 0.00 | 0-3 |
| 012 Río Lerma - Villalongín | 3 / 12 | 0.77 | 0.00 | 0-3 |
| 114 Lucerna-Abraham González | 1 / 19 | 0.67 | 0.00 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 6 / 30 | 0.67 | 0.00 | 0-4 |
| 555 Ribera de San Cosme - Insurg | 9 / 29 | 0.43 | 0.00 | 0-8 |
| 085 Rosas Moreno - Sullivan | 11 / 12 | 0.05 | 0.42 | 3-11 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 098 (30/30) a 086 (0/16)
2. Llevar **13 bicis** de 107-108 (45/56) a 260 (3/20)
3. Llevar **7 bicis** de 029 (19/26) a 012 (3/12)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

3002 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

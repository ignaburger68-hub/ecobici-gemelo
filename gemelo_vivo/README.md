# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 17:24 (hora de Ciudad de México).

## Último pronóstico: 02/12 17:24 a 18:24

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.3 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 117 Londres-Nápoles | 0 / 28 | 1.00 | 0.00 | 0-3 |
| 085 Rosas Moreno - Sullivan | 0 / 13 | 0.99 | 0.00 | 0-3 |
| 026 Reforma - Versalles | 0 / 8 | 0.99 | 0.06 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 0.98 | 24-28 |
| 020 Reforma- Río Támesis | 0 / 18 | 0.98 | 0.00 | 0-5 |
| 012 Río Lerma - Villalongín | 2 / 10 | 0.92 | 0.01 | 0-2 |
| 260 Av. Juárez-Balderas | 9 / 14 | 0.00 | 0.90 | 10-14 |
| 048 Independencia - Azueta | 0 / 8 | 0.89 | 0.21 | 1-8 |
| 086 Sullivan-Insurgentes | 12 / 14 | 0.06 | 0.88 | 3-13 |
| 116 Londres-Roma | 20 / 21 | 0.00 | 0.87 | 13-20 |

### Plan recomendado del camión

1. Llevar **18 bicis** de 555 (21/26) a 117 (0/28)
2. Llevar **9 bicis** de 260 (9/14) a 115 (6/19)
3. Llevar **9 bicis** de 450 (28/28) a 085 (0/13)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1127 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.038 |
| Sin resincronizar | 0.238 | 0.084 |
| Persistencia | 0.240 | 0.062 |
| Persistencia 0/1 | 0.240 | 0.062 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

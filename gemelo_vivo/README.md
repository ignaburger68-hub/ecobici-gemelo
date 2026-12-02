# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 17:10 (hora de Ciudad de México).

## Último pronóstico: 02/12 17:10 a 18:10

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
| 012 Río Lerma - Villalongín | 0 / 10 | 0.99 | 0.00 | 0-4 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 0.99 | 24-28 |
| 026 Reforma - Versalles | 0 / 10 | 0.99 | 0.01 | 0-5 |
| 086 Sullivan-Insurgentes | 14 / 14 | 0.01 | 0.99 | 6-14 |
| 010 Reforma - Ramírez | 1 / 22 | 0.98 | 0.00 | 0-5 |
| 113 General Prim-Versalles | 14 / 14 | 0.01 | 0.96 | 5-14 |
| 116 Londres-Roma | 20 / 21 | 0.00 | 0.94 | 17-21 |
| 117 Londres-Nápoles | 5 / 28 | 0.89 | 0.00 | 0-5 |
| 085 Rosas Moreno - Sullivan | 1 / 13 | 0.88 | 0.00 | 0-4 |
| 260 Av. Juárez-Balderas | 8 / 14 | 0.00 | 0.86 | 11-14 |

### Plan recomendado del camión

1. Llevar **12 bicis** de 086 (14/14) a 010 (1/22)
2. Llevar **15 bicis** de 116 (20/21) a 117 (5/28)
3. Llevar **7 bicis** de 260 (8/14) a 012 (0/10)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1126 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.109 | 0.037 |
| Sin resincronizar | 0.238 | 0.084 |
| Persistencia | 0.240 | 0.062 |
| Persistencia 0/1 | 0.240 | 0.062 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

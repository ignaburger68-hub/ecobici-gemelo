# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 02/12/2026 17:54 (hora de Ciudad de México).

## Último pronóstico: 02/12 17:54 a 18:54

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.6 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 14 / 14 | 0.00 | 1.00 | 12-14 |
| 012 Río Lerma - Villalongín | 0 / 9 | 1.00 | 0.01 | 0-5 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 1.00 | 26-28 |
| 555 Ribera de San Cosme - Insurg | 25 / 25 | 0.00 | 0.99 | 21-25 |
| 117 Londres-Nápoles | 0 / 28 | 0.98 | 0.00 | 0-4 |
| 086 Sullivan-Insurgentes | 14 / 14 | 0.19 | 0.95 | 1-12 |
| 115 Roma-Dinamarca | 2 / 20 | 0.93 | 0.00 | 0-4 |
| 085 Rosas Moreno - Sullivan | 2 / 13 | 0.90 | 0.00 | 0-5 |
| 026 Reforma - Versalles | 2 / 10 | 0.79 | 0.03 | 0-6 |
| 008 Reforma - General Prim | 4 / 12 | 0.78 | 0.01 | 0-5 |

### Plan recomendado del camión

1. Llevar **19 bicis** de 555 (25/25) a 117 (0/28)
2. Llevar **13 bicis** de 260 (14/14) a 115 (2/20)
3. Llevar **8 bicis** de 450 (28/28) a 012 (0/9)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1129 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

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

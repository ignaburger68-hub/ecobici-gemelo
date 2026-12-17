# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 21:58 (hora de Ciudad de México).

## Último pronóstico: 16/12 21:58 a 22:58

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**14.1 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 1.00 | 28-30 |
| 270 De la República-Ponciano Arr | 30 / 30 | 0.00 | 0.99 | 26-30 |
| 048 Independencia - Azueta | 9 / 9 | 0.00 | 0.99 | 6-9 |
| 029 Reforma - Bucareli | 32 / 32 | 0.00 | 0.99 | 27-32 |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.98 | 17-21 |
| 117 Londres-Nápoles | 1 / 29 | 0.96 | 0.00 | 0-1 |
| 026 Reforma - Versalles | 1 / 15 | 0.93 | 0.00 | 0-1 |
| 450 Ramos Arizpe- Av México Teno | 27 / 28 | 0.00 | 0.87 | 26-28 |
| 086 Sullivan-Insurgentes | 13 / 15 | 0.00 | 0.80 | 10-15 |
| 115 Roma-Dinamarca | 1 / 22 | 0.76 | 0.00 | 0-4 |

### Plan recomendado del camión

1. Llevar **11 bicis** de 098 (30/30) a 026 (1/15)
2. Llevar **19 bicis** de 270 (30/30) a 117 (1/29)
3. Llevar **13 bicis** de 029 (32/32) a 115 (1/22)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2135 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.095 | 0.050 |
| Sin resincronizar | 0.199 | 0.104 |
| Persistencia | 0.196 | 0.095 |
| Persistencia 0/1 | 0.196 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

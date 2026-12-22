# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 21/12/2026 19:16 (hora de Ciudad de México).

## Último pronóstico: 21/12 19:15 a 20:15

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**18.4 °C** · sin lluvia · viento 3 km/h · día hábil

El clima multiplica los **retiros por 0.93** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 029 Reforma - Bucareli | 29 / 29 | 0.00 | 1.00 | 26-29 |
| 270 De la República-Ponciano Arr | 26 / 26 | 0.00 | 1.00 | 24-26 |
| 555 Ribera de San Cosme - Insurg | 28 / 28 | 0.00 | 1.00 | 25-28 |
| 260 Av. Juárez-Balderas | 18 / 18 | 0.00 | 1.00 | 16-18 |
| 450 Ramos Arizpe- Av México Teno | 28 / 28 | 0.00 | 1.00 | 23-28 |
| 114 Lucerna-Abraham González | 0 / 19 | 0.98 | 0.00 | 0-6 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.98 | 7-10 |
| 086 Sullivan-Insurgentes | 15 / 15 | 0.00 | 0.98 | 11-15 |
| 113 General Prim-Versalles | 0 / 12 | 0.96 | 0.05 | 1-9 |
| 117 Londres-Nápoles | 1 / 29 | 0.85 | 0.00 | 0-8 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 555 (28/28) a 117 (1/29)
2. Llevar **16 bicis** de 270 (26/26) a 114 (0/19)
3. Llevar **15 bicis** de 029 (29/29) a 118 (1/18)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2481 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.093 | 0.050 |
| Sin resincronizar | 0.190 | 0.107 |
| Persistencia | 0.187 | 0.095 |
| Persistencia 0/1 | 0.187 | 0.095 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

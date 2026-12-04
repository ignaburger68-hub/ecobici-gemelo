# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 04:50 (hora de Ciudad de México).

## Último pronóstico: 03/12 22:56 a 23:56

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**11.4 °C** · sin lluvia · viento 4 km/h · día hábil

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.92** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | normal (±1 °C) | 0.944 | 0.951 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 112 Av. Morelos-Abraham González | 20 / 20 | 0.00 | 0.99 | 18-20 |
| 107-108 Tolsa-Balderas | 4 / 4 | 0.11 | 0.99 | 2-4 |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.97 | 6-11 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.97 | 16-20 |
| 116 Londres-Roma | 19 / 19 | 0.00 | 0.96 | 13-19 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.89 | 27-30 |
| 450 Ramos Arizpe- Av México Teno | 30 / 31 | 0.00 | 0.88 | 29-31 |
| 031 Hamburgo - Insurgentes | 1 / 33 | 0.85 | 0.00 | 1-7 |
| 113 General Prim-Versalles | 1 / 13 | 0.79 | 0.00 | 0-3 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.67 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **14 bicis** de 450 (30/31) a 031 (1/33)
2. Llevar **8 bicis** de 098 (29/30) a 113 (1/13)
3. Llevar **14 bicis** de 555 (32/35) a 010 (2/23)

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

# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 03/12/2026 22:42 (hora de Ciudad de México).

## Último pronóstico: 03/12 22:42 a 23:42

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
| 107-108 Tolsa-Balderas | 4 / 4 | 0.16 | 0.99 | 1-4 |
| 555 Ribera de San Cosme - Insurg | 35 / 35 | 0.00 | 0.99 | 29-35 |
| 048 Independencia - Azueta | 11 / 11 | 0.01 | 0.98 | 6-11 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.95 | 14-20 |
| 450 Ramos Arizpe- Av México Teno | 30 / 31 | 0.00 | 0.83 | 29-31 |
| 098 Emilio Dondé-Av. Balderas | 29 / 30 | 0.00 | 0.82 | 27-30 |
| 259 Tómas Alva Edison-Ponciano A | 24 / 25 | 0.00 | 0.76 | 23-25 |
| 113 General Prim-Versalles | 1 / 13 | 0.73 | 0.00 | 0-2 |
| 112 Av. Morelos-Abraham González | 19 / 20 | 0.00 | 0.69 | 17-20 |
| 118 Liverpool-Dinamarca | 1 / 19 | 0.68 | 0.00 | 0-3 |

### Plan recomendado del camión

1. Llevar **16 bicis** de 555 (35/35) a 010 (2/23)
2. Llevar **8 bicis** de 450 (30/31) a 113 (1/13)
3. Llevar **12 bicis** de 098 (29/30) a 031 (5/32)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

1220 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.104 | 0.043 |
| Sin resincronizar | 0.223 | 0.092 |
| Persistencia | 0.226 | 0.077 |
| Persistencia 0/1 | 0.226 | 0.077 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

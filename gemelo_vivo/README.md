# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 20/12/2026 15:40 (hora de Ciudad de México).

## Último pronóstico: 20/12 15:40 a 16:40

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**21.9 °C** · sin lluvia · viento 4 km/h · día fin de semana

El clima multiplica los **retiros por 0.91** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | < 5 km/h | 0.943 | 0.954 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 048 Independencia - Azueta | 10 / 10 | 0.00 | 0.99 | 6-10 |
| 260 Av. Juárez-Balderas | 16 / 16 | 0.00 | 0.99 | 13-16 |
| 255 José Rosas Moreno-Guillermo  | 0 / 31 | 0.96 | 0.00 | 0-6 |
| 031 Hamburgo - Insurgentes | 34 / 35 | 0.00 | 0.95 | 30-35 |
| 029 Reforma - Bucareli | 32 / 33 | 0.00 | 0.94 | 30-33 |
| 118 Liverpool-Dinamarca | 16 / 17 | 0.00 | 0.90 | 13-17 |
| 117 Londres-Nápoles | 30 / 31 | 0.00 | 0.88 | 27-31 |
| 098 Emilio Dondé-Av. Balderas | 29 / 31 | 0.00 | 0.75 | 26-31 |
| 270 De la República-Ponciano Arr | 23 / 28 | 0.00 | 0.65 | 23-28 |
| 085 Rosas Moreno - Sullivan | 1 / 14 | 0.56 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **20 bicis** de 031 (34/35) a 255 (0/31)
2. Llevar **9 bicis** de 260 (16/16) a 026 (1/15)
3. Llevar **12 bicis** de 029 (32/33) a 256 (2/23)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2395 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.092 | 0.050 |
| Sin resincronizar | 0.191 | 0.108 |
| Persistencia | 0.188 | 0.097 |
| Persistencia 0/1 | 0.188 | 0.097 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

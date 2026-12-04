# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 04/12/2026 06:01 (hora de Ciudad de México).

## Último pronóstico: 04/12 06:01 a 07:01

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**9.7 °C** · sin lluvia · viento 0 km/h · día hábil

El clima multiplica los **retiros por 0.98** y las **devoluciones por 1.00** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | < 5 km/h | 0.988 | 0.985 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 113 General Prim-Versalles | 0 / 12 | 1.00 | 0.00 | 0-3 |
| 048 Independencia - Azueta | 11 / 11 | 0.00 | 0.99 | 8-11 |
| 107-108 Tolsa-Balderas | 2 / 2 | 0.98 | 0.99 | 0-1 |
| 260 Av. Juárez-Balderas | 20 / 20 | 0.00 | 0.97 | 13-20 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.97 | 0.00 | 1-8 |
| 085 Rosas Moreno - Sullivan | 11 / 13 | 0.00 | 0.56 | 9-13 |
| 450 Ramos Arizpe- Av México Teno | 29 / 30 | 0.00 | 0.50 | 26-30 |
| 270 De la República-Ponciano Arr | 24 / 28 | 0.00 | 0.32 | 23-28 |
| 119 Turín-Abraham González | 24 / 26 | 0.00 | 0.24 | 21-26 |
| 031 Hamburgo - Insurgentes | 2 / 33 | 0.19 | 0.00 | 1-7 |

### Plan recomendado del camión

1. Llevar **5 bicis** de 048 (11/11) a 113 (0/12)
2. Llevar **6 bicis** de 085 (11/13) a 256 (7/20)
3. Llevar **4 bicis** de 260 (20/20) a 118 (0/19)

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

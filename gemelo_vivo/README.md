# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 16/12/2026 18:23 (hora de Ciudad de México).

## Último pronóstico: 16/12 18:23 a 19:23

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**20.4 °C** · sin lluvia · viento 8 km/h · día hábil

El clima multiplica los **retiros por 0.90** y las **devoluciones por 0.94** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.988 | 0.981 |
| lluvia previa | seco antes | 0.990 | 1.001 |
| temperatura | más cálido (1 a 3 °C) | 1.019 | 1.036 |
| viento | 5-10 km/h | 0.872 | 0.905 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 098 Emilio Dondé-Av. Balderas | 30 / 30 | 0.00 | 0.99 | 26-30 |
| 116 Londres-Roma | 20 / 20 | 0.00 | 0.99 | 10-19 |
| 260 Av. Juárez-Balderas | 20 / 21 | 0.00 | 0.99 | 19-21 |
| 048 Independencia - Azueta | 9 / 10 | 0.00 | 0.97 | 7-10 |
| 555 Ribera de San Cosme - Insurg | 27 / 34 | 0.00 | 0.96 | 32-34 |
| 085 Rosas Moreno - Sullivan | 0 / 11 | 0.96 | 0.03 | 0-6 |
| 029 Reforma - Bucareli | 27 / 33 | 0.00 | 0.94 | 30-33 |
| 113 General Prim-Versalles | 2 / 12 | 0.94 | 0.00 | 0-3 |
| 450 Ramos Arizpe- Av México Teno | 20 / 26 | 0.00 | 0.91 | 23-26 |
| 115 Roma-Dinamarca | 3 / 22 | 0.83 | 0.00 | 0-5 |

### Plan recomendado del camión

1. Llevar **17 bicis** de 555 (27/34) a 115 (3/22)
2. Llevar **10 bicis** de 260 (20/21) a 113 (2/12)
3. Llevar **12 bicis** de 029 (27/33) a 020 (2/17)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2120 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.096 | 0.049 |
| Sin resincronizar | 0.199 | 0.104 |
| Persistencia | 0.197 | 0.094 |
| Persistencia 0/1 | 0.197 | 0.094 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

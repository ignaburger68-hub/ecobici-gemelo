# Gemelo digital Ecobici · en vivo

Página actualizada automáticamente el 26/12/2026 19:46 (hora de Ciudad de México).

## Último pronóstico: 26/12 19:46 a 20:46

![Mapa](ultimo/mapa.png)

### Clima pronosticado de la hora y su efecto en la demanda

_La hora todavía no termina: el clima es el pronóstico meteorológico (Open-Meteo)._

**16.3 °C** · sin lluvia · viento 11 km/h · día fin de semana

El clima multiplica los **retiros por 0.97** y las **devoluciones por 0.99** (1,00 = sin efecto).

| Variable | Condición | Factor retiros | Factor devoluciones |
| --- | --- | --- | --- |
| lluvia | sin lluvia | 0.991 | 0.996 |
| lluvia previa | seco antes | 1.006 | 1.009 |
| temperatura | normal (±1 °C) | 0.977 | 0.981 |
| viento | 10-15 km/h | 1.000 | 1.000 |

| Estación | Bicis / capacidad | P(vacía) | P(llena) | Bicis en 1 h (IC 80 %) |
| --- | --- | --- | --- | --- |
| 260 Av. Juárez-Balderas | 21 / 21 | 0.00 | 0.99 | 16-21 |
| 118 Liverpool-Dinamarca | 0 / 19 | 0.98 | 0.00 | 0-3 |
| 008 Reforma - General Prim | 0 / 17 | 0.97 | 0.01 | 0-9 |
| 098 Emilio Dondé-Av. Balderas | 30 / 31 | 0.00 | 0.77 | 28-31 |
| 026 Reforma - Versalles | 13 / 15 | 0.00 | 0.77 | 10-15 |
| 115 Roma-Dinamarca | 1 / 25 | 0.68 | 0.00 | 1-10 |
| 029 Reforma - Bucareli | 31 / 34 | 0.00 | 0.58 | 26-34 |
| 085 Rosas Moreno - Sullivan | 13 / 15 | 0.00 | 0.49 | 11-15 |
| 555 Ribera de San Cosme - Insurg | 2 / 34 | 0.43 | 0.00 | 0-8 |
| 010 Reforma - Ramírez | 3 / 27 | 0.39 | 0.00 | 1-10 |

### Plan recomendado del camión

1. Llevar **9 bicis** de 260 (21/21) a 008 (0/17)
2. Llevar **7 bicis** de 026 (13/15) a 118 (0/19)
3. Llevar **11 bicis** de 029 (31/34) a 115 (1/25)

## ¿Qué tan bien pronostica? (pronósticos hechos en tiempo real, ya evaluados)

2838 pronósticos evaluados contra lo que ocurrió una hora después (sin estaciones con camión del operador). Menor es mejor; decir siempre 50 % da 0,25.

| Modelo | Brier vacía | Brier llena |
| --- | --- | --- |
| Gemelo | 0.087 | 0.047 |
| Sin resincronizar | 0.181 | 0.107 |
| Persistencia | 0.170 | 0.091 |
| Persistencia 0/1 | 0.170 | 0.091 |

![Brier por día](brier_vivo.png)

## Detalle

![Abanico](ultimo/abanico.png)

Archivos: `pronosticos.csv` (cada pronóstico), `evaluaciones.csv` (lo que ocurrió), `resumen_vivo.csv` (puntajes), `ultimo/` (tablas y resumen del último ciclo).

# Proyectos de Diseño Lógico

**Curso:** EL-3307 Diseño Lógico  
**Estudiantes:**  
- Kimberley Morales  
- Angie Hernández  

Este repositorio resume tres proyectos desarrollados durante el curso, enfocados en lógica combinacional, secuencial y control microprogramado.

---

## Proyecto 1: Lógica Combinacional

### Descripción
Sistema digital que procesa dos entradas:
- Binaria (4 bits)
- Decimal (10 bits)

Ambas se muestran en un display de 7 segmentos.

### Funcionalidades
- Visualización de:
  - Binario en hexadecimal
  - Decimal
  - Resultado de suma (MSD y LSD)
- Selección mediante multiplexores

### Implementación
- Solo compuertas lógicas
- Montaje en protoboard
- Uso de sumador integrado permitido

---

## Proyecto 2: Lógica Secuencial

### Descripción
Control de un sistema de mezcla de líquidos usando una máquina de estados.

### Funcionalidades
- Control de válvulas (V1, V2, V3)
- Selección de 2 o 3 ingredientes
- Temporizador configurable
- Botones START/STOP
- Sensores de nivel

### Implementación
- Flip-flops + lógica combinacional
- FSM optimizada (mínimos estados)
- Salidas con LEDs o displays

---

## Proyecto 3: Control Microprogramado

### Descripción
Implementación de un multiplicador secuencial de 4x4 bits con control microprogramado.

### Funcionamiento
- Operaciones de suma y desplazamiento
- Evaluación del bit Q0
- Uso de contador descendente

### Componentes
- Registros A, B y Q
- Contador P
- Flip-flop de acarreo
- Unidad de control

### Implementación
- Simulación + versión física
- Control microprogramado y por FSM

---

## Consideraciones

- Funcionamiento estable obligatorio
- Cableado ordenado
- Dominio total en presentación

---

## Conclusión

Los proyectos permiten aplicar:
- Lógica combinacional
- Máquinas de estados
- Arquitectura y control digital

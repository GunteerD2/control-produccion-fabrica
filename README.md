# control-produccion-fabrica
MiniProyecto02 - Control de producción de una fábrica en ensamblador MIPS (UCOM250)
# Control de producción de una fábrica

**Asignatura:** UCOM250 - Organización y Arquitectura de Computadoras  
**Integrantes:** Daniel Borbor, Alex Naranjo  
**Año:** 2026  
**Fecha:** 19 de noviembre de 2026

---

## Descripción

### Escenario

Una fábrica de componentes electrónicos requiere un programa que procese información de su producción diaria. El sistema registra inicialmente 24 unidades fabricadas y 40 unidades correspondientes a un segundo registro de producción. A partir de estos datos, se realizan operaciones de suma y resta para obtener valores intermedios relacionados con cantidades acumuladas y diferencias de producción. Algunas instrucciones utilizan resultados generados anteriormente, mientras otras modifican registros que ya han sido consultados.

Después de realizar las operaciones, el sistema verifica el resultado de una suma para establecer el estado del procesamiento. Si el valor calculado es distinto de cero, se almacena el código 303, que identifica un proceso de producción registrado; si el resultado es cero, se almacena cero. El programa utiliza una posición específica de memoria para conservar este estado y permitir su posterior consulta.

## Historial de versiones

| Versión | Fecha | Descripción |
|---------|-------|-------------|
| v1.0 | 19/11/2026 | Documentación inicial: descripción, análisis, implementación en MIPS (`proyecto03.s`) y capturas en Mipsy Web. |
| v1.1 | 26/11/2026 | Actualización de la documentación: formatos R, I y J, datapath y hazards del pipeline. |
| v1.2 | 28/11/2026 | Modelos de ejecución (secuencial y segmentado de 5 etapas), clasificación de riesgos (RAW, WAR, WAW, RAR, estructural y control) y evaluación de estrategias de solución. |
| v1.3 | 07/12/2026 | Localidad temporal y espacial: accesos a memoria de datos y direcciones efectivas, registros de uso repetido, categorización de los patrones de acceso y análisis de caché (mapeo directo, asociativo por conjuntos y completamente asociativo). |

### v1.1 – Cambios (26/11/2026)

**Agregado**
- Identificación de instrucciones por formato: R (`add`, `sub`), I (`lw`, `sw`) y J (`j`), con campos, registros, operación y efecto sobre el estado del procesador (Tabla 2).
- Descripción de los componentes del datapath: PC, memoria de instrucciones, banco de registros, ALU, memoria de datos, multiplexores y unidad de control.
- Análisis de dependencias del pipeline de 5 etapas (Tabla 3), con 14 casos:
  - Datos (RAW), incluido el load-use de `lw` → `add`.
  - Nombre: WAR sobre `$t2` y WAW sobre `$t6`.
  - Control: `beq` y `j`.

**Corregido**
- Fila 8 de hazards (`addi $t1` → `sw`): el forwarding del dato es EX→EX, con MEM/WB→MEM como alternativa según el diseño.
- Columna "Operación requerida" renombrada a "Registros fuente / destino".
- Título "Identificación…", párrafos vacíos y anchos de tabla.


### v1.2 – Cambios (28/11/2026)

**Agregado**
- Modelos de ejecución (Tabla 4): tiempos por etapa (IF 200, ID 100, EX 200, MEM 200, WB 100 ps) y supuestos de lectura/escritura de registros (escritura en la 1.ª mitad del ciclo, lectura en la 2.ª).
- Escenario A (secuencial no segmentado, 800 ps por instrucción) y escenarios B–E (segmentado de 5 etapas) sobre la traza de 23 instrucciones ejecutadas.
- Clasificación de riesgos (Tabla 5): RAW, WAR, WAW, RAR, estructural y de control, indicando cuáles son hazards reales en un pipeline en orden.
- Estrategias de solución (Tabla 6): stall, forwarding, separación de memorias, flush y renombramiento de registros (solo como análisis).
- Resultados (Tabla 7, Figuras 3 y 4): A = 18 400 ps; B (ideal) = 5 400 ps; C (solo stall) = 9 200 ps; D (forwarding + stall + flush, memorias separadas) = 6 000 ps; E (D con memoria unificada) = 6 200 ps.
- Entradas nuevas en el índice y un párrafo adicional en las conclusiones.


### v1.3 – Cambios (07/12/2026)

**Agregado**
- Instrucciones que acceden a la memoria de datos y sus direcciones efectivas (Tabla 8, Figura 5), con `.data` desde `0x10010000`:
  - `lw $t2, 0($s6)` → `0x10010000` (`produccion`).
  - `lw $t9, 0($s7)` → `0x10010018` (`registro`).
  - `sw $t1, 0($s0)` → `0x10010030` (`estado`).
- Registros de uso repetido (Tabla 9, Figura 6): `$t2`, `$t3`, `$at`, `$zero` y `$t4` concentran 28 de los 48 accesos al banco de registros (58 %).
- Categorización de los patrones de acceso según localidad temporal y espacial, distinguiendo memoria de instrucciones, memoria de datos y banco de registros (Tabla 10).
- Análisis de caché de 4 líneas con bloques de 16, 32 y 64 B en mapeo directo, asociativo por conjuntos (2 vías) y completamente asociativo (Tablas 11 y 12): datos 0/3, 1/3 y 2/3 aciertos; instrucciones 16/23, 19/23 y 21/23.
- Tres entradas nuevas en el índice y un párrafo adicional en las conclusiones.



### Referencias utilizadas

1. insou22. (n.d.). *Mipsy* [Software]. GitHub. https://github.com/insou22/mipsy

2. Patterson, D. A., & Hennessy, J. L. (2021). *Computer organization and design: The hardware/software interface* (6th ed.). Morgan Kaufmann.

3. School of Computer Science and Engineering, University of New South Wales. (n.d.). *MIPS instruction set*. COMP1521 Computer Systems Fundamentals. https://cgi.cse.unsw.edu.au/~cs1521/26T1/resources/mips-guide.html

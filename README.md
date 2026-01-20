# Motorola 88110 Assembly Compressor

> [!WARNING]
> **Aviso de Integridad Académica**
>
> Este repositorio se publica estrictamente con fines **educativos y de demostración profesional**. Su objetivo es documentar las competencias adquiridas en programación a bajo nivel y arquitectura de computadores.
>
> Se advierte a los estudiantes actuales de la **ETSIINF (UPM)** que el uso de este código, total o parcial, en entregas académicas constituye una falta grave de plagio, sancionable según la normativa universitaria. El autor declina cualquier responsabilidad derivada del uso indebido de este material.

## Descripción
Implementación de bajo nivel de un algoritmo de compresión y descompresión de datos (variante RLE - Run Length Encoding) para la arquitectura RISC **Motorola 88110**.

Este proyecto académico aborda la manipulación directa de memoria, la gestión manual de la pila de llamadas (stack frames) y la optimización de uso de registros en un entorno de recursos limitados.

## Características Técnicas
* **Arquitectura:** Motorola 88110 (RISC).
* **Algoritmo:** Compresión basada en repeticiones (RLE).
    * Secuencias repetidas (3-255 bytes) se comprimen en 2 bytes (marcador + contador).
    * Secuencias no repetidas se prefijan con un flag de longitud.
* **Gestión de Memoria:** Manipulación directa de punteros de lectura/escritura.
* **Convención de Llamadas:** Implementación manual de prólogos y epílogos de subrutinas, salvaguarda de registros y gestión del *Frame Pointer* (`r30`).

## Estructura del Código
El núcleo del proyecto se encuentra en `src/compression.ens` y contiene las rutinas principales:
* **Gestión de Cadenas:** `LongCad` (cálculo de longitud), `BuscaCad` (búsqueda de patrones) y `CoincidenCad` (comparación de memoria).
* **Manipulación de Bits:** `PoneBitA1` y `LeeBit` para la gestión precisa de las cabeceras comprimidas.

* `Comprime`: Analiza el buffer de entrada y genera el stream comprimido.
* `Descomprime`: Reconstruye los datos originales a partir del formato comprimido.


## Cómo Ejecutar
Este código está diseñado para el simulador académico **M88110**.
1. Cargar el archivo `src/compression.ens` en el simulador.
2. Inicializar la memoria en la dirección `0x1000` con los datos de prueba.
3. Ejecutar la subrutina `Comprime` y `Descomprime`.
4. Verificar la salida en la dirección de memoria destino.

## Aprendizajes
* Profundización en el ciclo de instrucción de procesadores RISC.
* Depuración de código a nivel de registro y memoria hexadecimal.
* Importancia de la convención de llamadas para la integridad de la pila.
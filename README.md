# Datapath Monociclo MIPS de 32 bits — Simulación en ModelSim
Implementación en verilog de un procesador MIPS monociclo con Datapath completo.

Esta implementación cubre las 13 instrucciones obligatorias de formatos R, I y J y los casos adicionales de `tb_Datapath`. Los módulos RTL (`Control.v`, `ALUControl.v`, `RegisterFile.v`, `ALU.v` y `DatapathCompleto.v`) implementan el *datapath* y memorias, mientras que `tb_Datapath.v` corresponde al *testbench* de simulación y verificación.

Este repositorio contiene el diseño RTL en Verilog y el *testbench* de verificación del *datapath* monociclo MIPS de 32 bits (`DatapathCompleto`).


 Herramienta y versión

* Herramienta: ModelSim (`vsim` / ModelSim-Altera Starter Edition, versión 2020.1 o posterior)
* Lenguaje de descripción de hardware: Verilog HDL (con directiva `` `timescale 1ns/1ps `` en el *testbench*)


 Dependencias

El módulo principal y el *testbench* dependen de los siguientes archivos Verilog ubicados en el directorio de trabajo:

* `Control.v` (decodificador de señales de control a partir de `Opcode`)
* `ALUControl.v` (generación de `ALUControlOut` según `ALUOp`, `Funct` y `Opcode`)
* `RegisterFile.v` (banco de 32 registros de 32 bits con lectura combinacional, escritura síncrona y protección de `$zero`)
* `ALU.v` (unidad aritmético-lógica de 32 bits con señal `Zero`)
* `DatapathCompleto.v` (integración del *datapath* monociclo, `InstrMem`, `DataMem`, `PC` y lógica combinacional/secuencial)
* `tb_Datapath.v` (banco de pruebas que instancia `DatapathCompleto`, genera `clk` y `reset`, ejecuta 190 ns y valida los 15 casos en consola)


  Instrucciones

R        --> 'add', 'slt'

I        --> 'lw', 'sw', 'slti', 'addi', 'beq', 'bne', 'bgtz'

J        --> 'j'

ESpecial --> 'nop'


  Programa de prueba


 Pasos para reproducir las simulaciones

1. Abre ModelSim y establece tu carpeta del proyecto como directorio de trabajo (por ejemplo, `cd {ruta/del/proyecto/Cmips_modelsim}`).
2. Compila los archivos fuente y el *testbench* en la librería `work` usando `vlog`:
   `vlog Control.v ALUControl.v RegisterFile.v ALU.v DatapathCompleto.v tb_Datapath.v`
3. Inicia la simulación sobre el *testbench* `tb_Datapath`:
   `vsim work.tb_Datapath`
4. Si deseas inspeccionar las formas de onda, abre la ventana **Wave** (`view wave`) y agrega las señales de `tb_Datapath` y `dut` (`add wave -r /tb_Datapath/*`), configurando el formato de visualización deseado (hexadecimal para señales como `Instr` y `PCJump`, y decimal/sin signo para valores como `PC`, `ALUSrcB` y `ALUResult`).
5. Ejecuta la simulación completa con `run -all`:
   `tb_Datapath` aplica `reset = 1`, lo desactiva en `#10`, avanza `#180` (hasta `190 ns`), imprime los 15 resultados (`1.` a `15.`) en la consola `Transcript` y llama a `$finish`.

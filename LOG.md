## Sábado, 14-sep-2019

Para obtener la salida en ensamblador de un programa c ejecutamos lo siguiente:

```
/opt/riscv32i/bin/riscv32-unknown-elf-gcc -march=rv32im   -S firmware.c
```

Ya tengo hola mundo en s  
Los binarios que genera el rars se pueden grabar directamente en la flash y funcionan :-)  

La síntesis del riscv tarda 3:37 (213.83 seconds)

Voy a empezar a separarlo en bloques de icestudio para eliminar las dependencias externas de ficheros verilog
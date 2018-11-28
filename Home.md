### Introducción.
El siguiente tutorial muestra los pasos a seguir para realizar una reconfiguración parcial de un módulo HLS utilizando Petalinux e interconexión AXI Stream utilizando Vivado 16.4. El módulo HLS inicialmente se configurará como un sumador simple de dos arreglos de entrada (A + B ) y se podrá reconfigurar mientras la FPGA se mantiene encendida en la operación A + 3B  o en el sumador inicial. 


### Consideraciones.
* Este tutorial requiere la licencia para Reconfiguración Parcial de Vivado.
* Las reconfiguraciones que se vayan a aplicar deben de tener las mismas entradas y salidas, ya que el módulo HLS que se define como reconfigurable posee entradas y salidas fijas para acoplarse con el resto del proyecto.
* Al realizar la reconfiguración el módulo HLS se debe de poner en alta impedancia o realizar un controlador que detenga el sistema mientras esta termina para evitar el procesamiento de datos erróneos.
* Se debe crear un bitstream para realizar una configuración total de la FPGA (Boot) y otros parciales para las reconfiguraciones del módulo HLS 

### Resumen.
Para facilitar su comprensión el tutorial se dividirá en 4 partes:

1. **Creación de los IP que se utilizarán como reconfiguraciones para el módulo con Vivado HLS**

En el caso de este tutorial se creara un IP de un sumador simple de dos arreglos de entrada y un restador (tener en cuenta que todos los IP deben de tener las mismas entradas y salidas). 

2. **Lógica estática y partición reconfigurable con Vivado.**
 
En esta sección se creará el proyecto de Vivado en el que se integrarán los IP generados en el punto anterior y se creara un Block Design junto con otros IP necesarios, se generará un checkpoint de la lógica estática del proyecto  y se realizará una partición reconfigurable para la lógica dinámica (Floorplanning)

3. **Definición de las reconfiguraciones, enlazamiento de las lógicas (dinámica y estática)  y creación de los bitstreams parciales y total**

En esta sección se creara un archivo tcl que definirá e implementará  las reconfiguraciones totales y parciales, enlazará la lógica dinámica y estática  y creará los bitstreams necesarios

4. **Driver y Petalinux**

Se explicará como identificar los bitstreams parciales alojados en la tarjeta SD y guardarlos en memoria para agilizar el acceso a ellos, así como el uso del driver **xdevcfg** para cargarlos en la lógica programable a través de interfase PCAP y como adaptar el diseño a un proyecto de petalinux


### Primera Parte: Creación de los IP que se utilizarán como reconfiguraciones (Vivado HLS).

1.Utilice los archivos que se encuentran sobre la ruta:
```bash
Multi-FPGANeural/tutorial_codes/partial_reconfiguration/hls/ 
```

2.Corra el script sobre la ruta anterior, llamado **run_hls_script.tcl**, escribiendo en el shell:

```bash
vivado_hls run_hls_script.tcl
```

Este script creará unas carpetas con los IP del sumador y restador, las cuales en el siguiente paso se deben de incluir como repositorio en el proyecto de Vivado para que pueda reconocer nuestro nuevo IP 


### **Segunda Parte:  Lógica estática y partición reconfigurable (Vivado).**
Para crear nuestro proyecto inicial de Vivado:

1. Elabore un proyecto nuevo y agregue la Zedboard como placa objetivo.
2. Ingrese el IP del sumador (creado en el paso anterior) al repositorio de IPs de Vivado.
3. Para facilitar la creación del block design, copie en el directorio de su proyecto de Vivado, el script que se encuentra en la ruta: 
```bash
Multi-FPGANeural/tutorial_codes/partial_reconfiguration/viv/vivado.tcl 
```
4. En la entrada de comandos de tcl de Vivado, ingrese:
```tcl
source vivado.tcl
```
5. Se deberá haber creado el block design del proyecto.

![Block design](https://github.com/cadriansalazarg/Multi-FPGANeural/raw/master/wikiimages/hls_accel.png)


## Notas

* Verifique la conexión entre el AXI-DMA y el Zynq se realiza por el puerto HP.
* Se incluye el AXI-Timer para realizar las mediciones de timing
* Asegurese que el AXI-DMA se encuentra configurado de la siguiente manera: width of buffer length 23, memory map data width 32, stream data width 32, max burst size 256; scatter gather, micro dma y transferencias desalineadas deshabilitadas.


6. Genere los productos de salida (Generate Output Products) y cree el HDL-wrapper para el block design

7. Abra el archivo system_HLS_accel_0_0.v, agregue la propiedad (* BLACK_BOX *) en la linea 57, la cual define al módulo HLS como una caja negra,  y luego sintetice el proyecto y abra el diseño elaborado. Este archivo se encuentra en modo solo de lectura, por lo que para modificarlo se deberá de abrir con un editor de texto externo, su ruta se muestra en el recuadro rojo de la siguiente imagen

![Block design](https://github.com/aarroyo23r/Partial_Reconfiguration/blob/master/images/BBproperty.png)


## Notas

* Al aplicar la propiedad del punto 7 en el diseño de síntesis creado, en la Netlist se debe de presentar el 
módulo HLS_accel_0 con su símbolo en negro (lo que significa que se esta procesando como una caja negra). Si su símbolo es del mismo color que los demás se debe de ingresar el siguiente comando en el shell para forzar a vivado que tome este módulo como una caja negra 

```tcl
update_design -cells system_i/HLS_accel_0 -black_box
```

![Block design](https://github.com/aarroyo23r/Partial_Reconfiguration/blob/master/images/BlackBoxVerification.png)


* Hasta este punto se definió el módulo HLS_accel_0 como una caja negra la cual posteriormente se configurará con la lógica dinámica y el resto del proyecto será lógica estática.



8. Cree una partición reconfigurable para nuestro módulo (Floorplanning) y guardela con el nombre pblock_HLS_accel_0

![Block design](https://github.com/aarroyo23r/Partial_Reconfiguration/blob/master/images/Floorplanning.png)

![Block design](https://github.com/aarroyo23r/Partial_Reconfiguration/blob/master/images/Floorplanning2.jpg)

9. Ejecute el siguiente comando en la consola Tcl

```tcl
set_property RESET_AFTER_RECONFIG true [get_pblocks pblock_HLS_accel_0]
```

 Esto asegurará que todos los recursos en la Partición Reconfigurable se reinicien automáticamente cada vez que se carga un nuevo módulo en esta región.

10. Ejecute el siguiente comando en la consola Tcl

```tcl
set_property HD.RECONFIGURABLE true [get_cells system_i/HLS_accel_0]
```

11.Guarde los constraints generados bajo el nombre system_i_pblock.xdc. Este archivo se debe de ver de la siguiente manera

![Block design](https://github.com/aarroyo23r/Partial_Reconfiguration/blob/master/images/constraints.png)

12. Cree un checkpoint del proyecto con el nombre system_wrapper.dcp y guardarlo en la carpeta del proyecto (Lo que ocupamos es un checkpoint de la síntesis de la lógica estática que se realizó en los pasos anteriores ya que no es necesario sintetizarla en cada reconfiguración)

![Block design](https://github.com/aarroyo23r/Partial_Reconfiguration/blob/master/images/checkpoint.png)

13. Salir de Vivado


## Archivos generados en esta sección necesarios en pasos posteriores 

<table>
    <tr>
        <td>Archivo</td>
        <td>Ubicación</td>
    </tr>
    <tr>
        <td>Checkpoint de la lógica estática</td>
        <td>Se eligió donde guardar este archivo en el punto 12</td>
    </tr>
    <tr>
        <td>Archivo .V generado por el HDL wrapper  para el módulo HLS_accel_0_0</td>
        <td>proyecto/proyecto.srcs/sources_1/bd/system/ip/system_HLS_accel_0_0/synth/system_HLS_accel_0_0.v</td>
    </tr>
    <tr>
        <td>Constraints de la Partición reconfigurable</td>
        <td>
	constrs/system_i_pblock.xdc</td>
    </tr>
</table>





### Tercera Parte: Definición de las reconfiguraciones, enlazamiento de las lógicas (dinámica y estática)  y creación de los bitstreams parciales y total.




1. Copiar la carpeta del repositorio ubicada en la ruta 
```bash
Multi-FPGANeural/tutorial_codes/partial_reconfiguration/vivado/vivado_partial_reconfiguration
```
2. Copiar los ip que se generaron en la primer sección en la carpeta
```vivado_partial_reconfiguration/srcs/ip/``` con los nombres ```Sum``` y ```Sub``` para cada caso 

3.Verificar que todos los archivos .v nombrados en los archivos ```Sub.prj``` y ```Sum.prj``` ubicados en la ruta : ```vivado_partial_reconfiguration/srcs/prj``` existan.  

4. Copiar los archivos generados en la sección anterior a las siguientes rutas 



<table>
    <tr>
        <td>Archivo</td>
        <td>Ubicación</td>
    </tr>
    <tr>
        <td>Checkpoint de la lógica estática</td>
        <td>vivado_partial_reconfiguration/srcs/dcp/system_wrapper.dcp</td>
    </tr>
    <tr>
        <td>Archivo .V generado por el HDL wrapper  para el módulo HLS_accel_0_0</td>
        <td>vivado_partial_reconfiguration/srcs/hdl/system_HLS_accel_0_1.v</td>
    </tr>
    <tr>
        <td>Constraints de la Partición reconfigurable</td>
        <td>
	vivado_partial_reconfiguration/constrs/system_i_pblock.xdc</td>
    </tr>
</table>


## Nota

Despues de copiar estos archivos la carpeta  vivado_partial_reconfiguration debe quedar igual a la ubicada en la ruta del repositorio
```bash
Multi-FPGANeural/tutorial_codes/partial_reconfiguration/vivado/ready_to_test
```

5. Copiar el script de vivado que se encuentra en el servidor en la ruta: 
```bash
Documents/Vivado_Folder/scriptVivado.sh 
```
en la carpeta de nuestro proyecto  (vivado_partial_reconfiguration/scriptVivado.sh)

6.Abrir el script que se copió a la carpeta del proyecto y sustituir la última línea (vivado &) por :
```bash
vivado -mode batch -source ./scripts/design.tcl -notrace & 
```
7. Ejecutar el script modificado y verificar que las configuraciones se realizaron de forma correcta

![Block design](https://github.com/aarroyo23r/Partial_Reconfiguration/blob/master/images/Part3.png)





<details><summary>Mostrar Explicación del archivo design.tcl</summary>
<p>

Se explicará el archivo design.tcl  por fragmentos.



El siguiente fragmento de código genera las secuencias de comandos tcl de Vivado Partial Reconfiguration y hace que las rutinas correspondientes estén disponibles.

```tcl
###############################################################
###   Tcl Variables
###############################################################
####Define location for "Tcl" directory. Defaults to "./Tcl"
set tclHome "./scripts/tcl"
if {[file exists $tclHome]} {
   set tclDir $tclHome
} elseif {[file exists "./tcl"]} {
   set tclDir  "./tcl"
} else {
   error "ERROR: No valid location found for required Tcl scripts. Set \$tclDir in design.tcl to a valid location."
}
puts "Setting TCL dir to $tclDir"

####Source required Tcl Procs
source $tclDir/design_utils.tcl
source $tclDir/log_utils.tcl
source $tclDir/synth_utils.tcl
source $tclDir/impl_utils.tcl
source $tclDir/hd_floorplan_utils.tcl
```



Este fragmento de código configurá la FPGA objetivo, el paquete a utilizar y la calificación de velocidad para la implementación.


```tcl


###############################################################
### Define Part, Package, Speedgrade 
###############################################################
set device       "xc7z020"
set package      "clg484"
set speed        "-1"
set part         $device$package$speed
check_part $part
```



Este fragmento de código configura algunas variables básicas para controlar el flujo de la reconfiguración parcial y dónde se ubican los directorios de entrada y salida.
```tcl

###############################################################
###  Setup Variables
###############################################################
#set tclParams [list <param1> <value> <param2> <value> ... <paramN> <value>]
set tclParams [list hd.visual 1 \
              ]

####flow control
set run.rmSynth        1
set run.prImpl         1
set run.prVerify       1
set run.writeBitstream 1
set run.flatImpl       0

####Report and DCP controls - values: 0-required min; 1-few extra; 2-all
set verbose      1
set dcpLevel     1

####Output Directories
set synthDir  "./Synth"
set implDir   "./Implement"
set dcpDir    "./Checkpoint"
set bitDir    "./Bitstreams"

####Input Directories
set srcDir     "./srcs"
set xdcDir     "./constrs"
set rtlDir     "$srcDir/hdl"
set ipDir      "$srcDir/ip"
set prjDir     "$srcDir/prj"
```


Este fragmento de código define la lógica estática del diseño. La síntesis no se ejecutará en este módulo ya que ya tenemos un checkpoint del diseño de esta lógica.

```tcl
###############################################################
### Top Definition
###############################################################
set top "system_wrapper"
set static "static"
add_module $static
set_attribute module $static moduleName      $top
set_attribute module $static top_level       1
set_attribute module $static synthCheckpoint $srcDir/dcp/system_wrapper.dcp

```


```tcl
####################################################################
### RP Module Definitions
####################################################################
set module1 "HLS_accel"

set module1_variant1 "Sum"
set variant $module1_variant1
add_module $variant
set_attribute module $variant moduleName   $module1
set_attribute module $variant prj          $prjDir/$variant.prj
set_attribute module $variant xdc          $ipDir/$variant/constraints/HLS_accel_ooc.xdc
set_attribute module $variant synth        ${run.rmSynth}

set module1_variant2 "Sub"
set variant $module1_variant2
add_module $variant
set_attribute module $variant moduleName   $module1
set_attribute module $variant prj          $prjDir/$variant.prj
set_attribute module $variant xdc          $ipDir/$variant/constraints/HLS_accel_ooc.xdc
set_attribute module $variant synth        ${run.rmSynth}


set module1_inst1 "system_i/HLS_accel_0"

```




```tcl

########################################################################
### Configuration (Implementation) Definition - Replicate for each Config
########################################################################
set config "Config_${module1_variant1}" 

add_implementation $config
set_attribute impl $config top             $top
set_attribute impl $config pr.impl         1
set_attribute impl $config implXDC         [list $xdcDir/system_pin.xdc \
                                                 $xdcDir/system_pblock.xdc \
                                           ]
set_attribute impl $config impl            ${run.prImpl} 
set_attribute impl $config partitions      [list [list $static           $top           implement] \
                                                 [list $module1_variant1 $module1_inst1 implement] \
                                           ]
set_attribute impl $config verify          ${run.prVerify} 
set_attribute impl $config bitstream       ${run.writeBitstream} 
set_attribute impl $config cfgmem.pcap     1

########################################################################
### Configuration (Implementation) Definition - Replicate for each Config
########################################################################
set config "Config_${module1_variant2}" 

add_implementation $config
set_attribute impl $config top             $top
set_attribute impl $config pr.impl         1
set_attribute impl $config implXDC         [list $xdcDir/system_pin.xdc \
                                                 $xdcDir/system_pblock.xdc \
                                           ]
set_attribute impl $config impl            ${run.prImpl} 
set_attribute impl $config partitions      [list [list $static           $top           import]    \
                                                 [list $module1_variant2 $module1_inst1 implement] \
                                           ]
set_attribute impl $config verify          ${run.prVerify} 
set_attribute impl $config bitstream       ${run.writeBitstream}
set_attribute impl $config cfgmem.pcap     1


####################################################################
### Create Flat implementation run 
####################################################################

add_implementation Flat
set_attribute impl Flat top          $top
set_attribute impl Flat implXDC      [list $xdcDir/system_pin.xdc \
                                           $xdcDir/system_pblock.xdc \
                                     ]
set_attribute impl Flat partitions   [list [list $static           $top           implement] \
                                           [list $module1_variant1 $module1_inst1 implement] \
                                     ]
set_attribute impl Flat impl         ${run.flatImpl}
```


```tcl

########################################################################
### Task / flow portion
########################################################################
source $tclDir/run.tcl

exit
```
</p>
</details>


### Cuarta Parte: Driver y Petalinux.


1. Cree un nuevo proyecto en Petalinux. 
```tcl
petalinux-create -t project -n partial_reconfiguration --template zynq
```


2. Agregue el Hardware creado en la sección anterior usando el comando:
``` bash
petalinux-config --get-hw-description=../../Vivado_Folder/partial_reconfiguration/SDK/partial_reconfiguration.sdk/
```

3. Construya el device-tree de plantilla
``` bash
petalinux-build -c device-tree
```

4. Abra el device system-top.dts que se encuentra en la ruta:
``` bash
project-spec/meta-user/recipes-dt/device-tree/files/system-top.dts
```

5. Reemplace el contenido del archivo anterior por lo siguiente:
``` /dts-v1/;
/include/ "system-conf.dtsi"
/ {
};

&amba_pl {
	#address-cells = <1>;
	#size-cells = <1>;
	compatible = "simple-bus";
	ranges ;
	HLS_accel_0: HLS_accel@43c00000 {
		compatible = "xlnx,HLS-accel-1.0";
		interrupt-parent = <&intc>;
		interrupts = <0 31 4>;
		reg = <0x43c00000 0x10000>;
		xlnx,s-axi-control-bus-addr-width = <0x4>;
		xlnx,s-axi-control-bus-data-width = <0x20>;
	};
	axi_dma_0: dma@40400000 {
		#dma-cells = <1>;
		clock-names = "s_axi_lite_aclk", "m_axi_sg_aclk", "m_axi_mm2s_aclk", "m_axi_s2mm_aclk";
		clocks = <&clkc 15>, <&clkc 15>, <&clkc 15>, <&clkc 15>;
		compatible = "xlnx,axi-dma-1.00.a";
		interrupt-parent = <&intc>;
		interrupts = <0 29 4 0 30 4>;
		xlnx,mm2s-burst-size = <0x100>;
		xlnx,s2mm-burst-size = <0x100>;
		reg = <0x40400000 0x10000>;
		xlnx,addrwidth = <0x20>;
		dma-channel@40400000 {
			compatible = "xlnx,axi-dma-mm2s-channel";
			dma-channels = <0x1>;
			interrupts = <0 29 4>;
			xlnx,datawidth = <0x20>;
			xlnx,device-id = <0x0>;
		};
		dma-channel@40400030 {
			compatible = "xlnx,axi-dma-s2mm-channel";
			dma-channels = <0x1>;
			interrupts = <0 30 4>;
			xlnx,datawidth = <0x20>;
			xlnx,device-id = <0x0>;
		};
	};
	axidmatest_0: axidmatest@0 {
		compatible ="xlnx,axi-dma-test-1.00.a";
		dmas = <&axi_dma_0 0
			&axi_dma_0 1>;
		dma-names = "dma0", "dma1";
	};
	timer@42800000 {
		clock-frequency = <100000000>;
		clock-names = "ref_clk";
		clocks = <&clkc 0>;
		compatible = "generic-uio";
		interrupt-parent = <&intc>;
		interrupts = <0 32 4>;
		reg = <0x42800000 0x10000>;
		xlnx,count-width = <0x20>;
		xlnx,gen0-assert = <0x1>;
		xlnx,gen1-assert = <0x1>;
		xlnx,one-timer-only = <0x1>;
		xlnx,trig0-assert = <0x1>;
		xlnx,trig1-assert = <0x1>;
	};
};
```


6. Copiar el Bitstream completo que se encuentra en ```Vivado_Folder/partial_reconfiguration/Bitstreams/Config_Sum.bit``` con el nombre de download.bit en la carpeta ```<Petalinux_Proyect>/images/linux/```


7. Ingrese el comando ```petalinux-config``` y configure la opción kernel bootargs de manera idéntica al [tutorial](https://github.com/cadriansalazarg/Multi-FPGANeural/wiki/Configurando-el-driver-de-un-hardware-IPCore) pasado. El contenido debe ser:
```
console=ttyPS0,115200 earlyprintk uio_pdrv_genirq.of_id=generic-uio
```
8. Cree el módulo driver con el comando  ```petalinux-create -t modules -n reconfig --enable```
9. Remplace el archivo reconfig.c que se encuentra en el directorio ```project-spec/meta-user/recipes-modules/reconfig/reconfig/reconfig.c``` con el código que se encuentra en el directorio del repositorio ```Multi-FPGANeural/tutorial_codes/partial_reconfiguration/lnx_code/reconfig.c```.

10. Cree el programa de aplicación con el comando ```petalinux-create -t apps -n reconfig-test --enable```

11. Remplace el archivo reconfig-test.c que se encuentra en el directorio ```project-spec/meta-user/recipes-apps/reconfig-test/reconfig-test/reconfig-test.c``` con el que se encuentra en el directorio del repositorio ```Multi-FPGANeural/tutorial_codes/partial_reconfiguration/lnx_code/reconfig-test.c```.

12. Agregue en el directorio ```project-spec/meta-user/recipes-apps/reconfig-test/reconfig-test/``` el archivo reconfig.h que se encuentra en el repositorio bajo la ruta ```Multi-FPGANeural/tutorial_codes/partial_reconfiguration/lnx_code/reconfig.h```

13. Sustituya al archivo ```project-spec/meta-user/recipes-apps/reconfig-test/reconfig-test.bb``` con el siguiente contenido: 

```
#
# This file is the reconfig-test recipe.
#

SUMMARY = "Simple reconfig-test application"
SECTION = "PETALINUX/apps"
LICENSE = "MIT"
LIC_FILES_CHKSUM = "file://${COMMON_LICENSE_DIR}/MIT;md5=0835ade698e0bcf8506ecda2f7b4f302"

SRC_URI = "file://reconfig-test.c \
           file://Makefile \
           file://reconfig.h \
                  "

S = "${WORKDIR}"

do_compile() {
             oe_runmake
}

do_install() {
             install -d ${D}${bindir}
             install -m 0755 sum-test ${D}${bindir}
}


```

14. Genere la imagen del proyecto con ```petalinux-build```

15. Siga los pasos usuales para bootear su ZedBoard de la misma forma como se muestra en el [tutorial](https://github.com/cadriansalazarg/Multi-FPGANeural/wiki/Pasos-para-construir-una-imagen-de-tama%C3%B1o-m%C3%ADnimo) pasado.

16. Cree una carpeta con el nombre Reconfigurations/ dentro de la memoria SD

17. Copie los archivos ```Config_Sum_pblock_HLS_accel_0_partial.bit``` y ```Config_Sub_pblock_HLS_accel_0_partial.bit```  de la carpeta ```Vivado_Folder/partial_reconfiguration/Bitstreams/``` con los nombres ```Sum.bit``` y ```Sub.bit``` respectivamente a la carpeta Reconfigurations/ que se acaba de crear


### Evaluación
1. Ingrese el comando ``` modprobe reconfig ``` y  luego ```modprobe uio_pdrv_genirq```
2. Verifique la existencia de los archivos ``` /dev/uio0 ``` y ```/dev/axidmachar```
3. Ejecute el programa ```reconfig-test run``` para correr la configuración inicial (sumador).
4. Si el programa finaliza y no muestra ningún error, su ejecución fue exitosa y el resultado debe ser similar al de la imagen inferior:

![Resultado final correcto](https://github.com/aarroyo23r/Partial_Reconfiguration/blob/master/images/test_run.png)

5. Ejecute  ```reconfig-test sub``` para reconfigurar el modulo HLS a un restador y  ```reconfig-test run``` para probarlo .

6. El resultado debe ser similar al de la imagen inferior:

![Resultado final correcto]( https://github.com/aarroyo23r/Partial_Reconfiguration/blob/master/images/test_sub1.png)

![Resultado final correcto](https://github.com/aarroyo23r/Partial_Reconfiguration/blob/master/images/test_sub2.png)

7. Ejecute  ```reconfig-test sum``` para reconfigurar el modulo HLS de nuevo a un sumador y  ```reconfig-test run``` para probarlo .

8. El resultado debe ser similar al de la imagen inferior:

![Resultado final correcto]( https://github.com/aarroyo23r/Partial_Reconfiguration/blob/master/images/test_sum.png)

![Resultado final correcto]( https://github.com/aarroyo23r/Partial_Reconfiguration/blob/master/images/test_run.png)


### Nota
* El tiempo mostrado por el AXI-Timer incluye el tiempo de los prints.

* Las reconfiguraciónes tambien se pueden realizar utilizando los comandos:
```echo 1 > /sys/devices/soc0/amba/f8007000.devcfg/is_partial_bitstream```.
 
```cat /run/media/mmcblk0p1/Reconfigurations/(Sum o Sub).bit > /dev/xdevcfg  ```.




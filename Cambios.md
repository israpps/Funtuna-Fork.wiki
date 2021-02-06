# [1.0.0]

+ configurador:
		colores modificados (fondo negro, texto blanco)
		
	- archivos de configuracion:
			a la hora de cargar los ajustes  utilizará el nombre de archivo FUNTUNA.CNF (en la USB para evitar conflictos con FreeMcBoot, y en las mc para mantener el mismo nombre en todos lados)
		
	- eliminado seccion de codigo que mantenia la carpeta BOOT en la fecha mas alta que admite la PS2 (1 segundo antes de año nuevo 2100), generaba problemas para compilar y ahora no se necesita
		
+ BOOT.ELF:
		- interfaz grafica:
			restaurada la lectura de las cadenas de texto delimitador superior e inferior y cursores laterales permitiendote personalizarlas (esto fue anulado por HWNJ)
		- controladoras USB:
			si funtuna no puede encontrar los drivers USB en la carpeta mc?:/BOOT/ lo intentará en mc?:/SYS-CONF/
			(los drivers USB son "USBD.IRX" y "USBHDFSD.IRX")
			
			
		- Launch keys:
			 launch keys integradas modificadas:
			explicacion:
				HWNJ dejó las teclas de arranque por defecto que traia el FreeMcBoot original
					si FUNTUNA no puede leer el archivo de ajustes (o las launch  keys automaticas no existen en el archivo) 
					leerá las launch keys por defecto, si esto pasa y en la USB no hay una aplicacion en mass:/BOOT/BOOT.ELF
					funtuna se ejecutará a si mismo, generando un bucle infinito.
					
					
					ahora si esto sucede se ejecutará mc?:/BOOT/ULE.ELF
					y si no lo encuentra intentara con mc?:/BOOT/BOOT2.ELF
		
+ FORTUNA:
			en este paquete el archivo de fortuna ya no se encontrará en "BOOT", ahora se aloja en "BXEXEC-FUNTUNA"
			SE RUEGA ENCARECIDAMENTE NO BORRAR/COPIAR/CORTAR nada desde/hacia el interior de esta carpeta

***

# [1.0.4]

+ descargss:
de ahora en adelante las descargas no se haran desde psx-place.com o medisfire, sino de mi repositorio de github https://github.com/israpps/Funtuna-Fork/releases/tag/latest

+ paquetes de lanzamiento:
el paquete de descarga se encontrará en la capreta  __Release y será comprimida y despachada a la sección de lanzamientos por un BOT
ahora todos pueden hacer pull requests para proponer cambios al paquete de lanzamiento.


+ BOOT.ELF:
agregqda variable %VER% :
si en el Top delimiter aparece la cadena de texto %VER%, a la hora de ejecutsr el peograma se reemplazara por el numero de versión (permitiendo actualizar sin reescribir el archivo de configuración


+ ULE.ELF:
Reemplazado uLaunchELF 4.43a 41e4ebe con 4.43a_ISR rev1

+ CFG.ELF:
Re-añadida funcion faltante relacionsda a los drivers USB


***


# [1.0.7]

+ CFG.EFL
  - cambios menores al codigo

  - eliminados iconos integradospara reducir tamaño del archivo (esos archivos no están en uso)
+ BOOT.ELF
  - reemplazado logo "cargando" que estaba en desuso para reducir tamaño del archivo.


***


# [1.0.9]
añadida primer imagen de tarjeta de memoria de memory card anihilator, (proximamente se proveerá un tutorial para instalar FunTuna-fork con dicha imagen)

 + reemplazado PSU_ule.elf

   antes: uLaunchELF 4.37

   ahora: wLaunchELF 4.43a_ISR rev1
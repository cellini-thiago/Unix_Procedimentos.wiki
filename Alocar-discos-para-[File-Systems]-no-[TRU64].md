### Alocando discos para File Systems no Tru64

###

> Apos [**Storage_Teams**] alocar os discos, executar procedimento abaixo:

###

* Executar um [**syminq.antes**], salvando o mesmo em um arquivo:
<pre><code>[root@tru64] # syminq > syminq.antes</code></pre>

* Reconhecer os discos no servidor:
<pre><code>[root@stru64] # hwmgr -scan scsi
hwmgr: Scan request successfully initiated</code></pre>

* Após comando acima para reconhecer os discos, execute um [**syminq.depois**], salvando o mesmo em um arquivo:
<pre><code>[root@tru64] # syminq > syminq.depois</code></pre>

* Comparar os dois arquivos > [**syminq.antes** & **syminq.depois**] para identificar os discos apresentados no servidor:
<pre><code>[root@tru64] # diff syminq.antes syminq.depois
58a59
> /dev/rdisk/dsk2016c        EMC       SYMMETRIX    5874 1001687008  209715840</code></pre>

* 
root@snedigj11 # disklabel -r dsk2016c
  disklabel: Disk /dev/rdisk/dsk2016c is unlabeled
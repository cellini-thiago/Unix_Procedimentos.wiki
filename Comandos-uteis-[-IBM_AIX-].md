## Comandos [AIX]

### VERIFICAR [MEMORIA] NO [AIX]
<pre><code>[root@ibm_aix:/]# lsattr -El mem0
ent_mem_cap          I/O memory entitlement in Kbytes           False
goodsize       49152 Amount of usable physical memory in Mbytes False
mem_exp_factor       Memory expansion factor                    False
size           49152 Total amount of physical memory in Mbytes  False
var_mem_weight       Variable memory capacity weight            False
</code></pre>

### VERIFICAR [CPU] NO [AIX]
<pre><code>[root@ibm_aix:/]# lsdev -Cc processor
proc0  Available 00-00 Processor
proc8  Available 00-08 Processor
proc16 Available 00-16 Processor
proc24 Available 00-24 Processor
proc32 Available 00-32 Processor
proc40 Available 00-40 Processor</code></pre>


### VERIFICAR [DISCO] NO [AIX]
<pre><code>[root@ibm_aix:/]# inq    
Inquiry utility, Version V7.5.1.0 (Edit Level: 1655) built with SYMAPI Version V7.5.1.0 (Edit Level 1655)
Copyright (c) [1997-2012] EMC Corporation. All Rights Reserved.
For help type inq -h.
...............................................................................
...............................................................


-------------------------------------------------------------------------
DEVICE         :VEND    :PROD            :REV   :SER NUM    :CAP(kb)     
-------------------------------------------------------------------------
/dev/rhdisk0   :EMC     :SYMMETRIX       :5876  :10058a3000 :    77760000
/dev/rhdisk1   :EMC     :SYMMETRIX       :5876  :10058a4000 :    77760000
/dev/rhdisk2   :EMC     :SYMMETRIX       :5876  :1001bb9008 :    77760000</code></pre>


### VERIFICANDO [WWN] DOS DISCOS NO [AIX]
<pre><code>[root@ibm_aix #] for x in 0 1
> do
> lscfg -vl fcs$x | grep Net
> done
        Network Address.............C0507608CD94000C
        Network Address.............C0507608CD94000E</code></pre>

### VERIFICAR A QUANTIDADE DE CORS UTILIZADOS NOS [AIX].
<pre><code># lparstat -i | grep cpu</code></pre>

### Excluir ou Listar arquivos no [AIX] com o comando [FIND].
<pre><code>[root@ibm_aix #] find /var/perf/nmon -mtime +180 -exec rm -f {} \;</code></pre>

### LISTAR ARQUIVOS [NMON] DENTRO DA ESTRUTURA [/var/opt/intelig/coleta] DE [AGOSTO E SETEMBRO]:
<pre><code>[root@ibm_aix #] ls -la | egrep -v "Sep|Aug" |awk '{print "rm -f "$9}'</code></pre>

### EXCLUIR ARQUIVOS [NOMN] DENTRO DA ESTRUTURA [/var/opt/intelig/coleta] DE [AGOSTO] PARA TRAZ:
<pre><code>[root@ibm_aix #] ls -la | egrep -v "Sep|Aug" |awk '{print "rm -f "$9}' |sh -x</code></pre>

### STOP/START SERVIÇO [NETWORKER] NO [AIX]:

> Caso você precise iniciar / parar o serviço **EMC Networker** no **AIX**, eis o que você precisa fazer!

### Parar serviço:
<pre><code># nsr_shutdown
Parando o serviço: nsrexecd (22347918)
Aguardando serviço: nsrexecd (22347918)
Serviço nsrexecd (22347918) encerrado.</code></pre>

### Iniciar serviço:
<pre><code># /etc/rc.nsr start</code></pre>

### ATENÇÃO! É NORMAL QUE O SERVIÇO DO NETWORKER DEMORE DE SUBIR.

Done!
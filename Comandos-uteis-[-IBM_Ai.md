Comandos <AIX>


VERIFICAR <MEMORIA> NO <AIX>
[root@sneaix409:/]# lsattr -El mem0
ent_mem_cap          I/O memory entitlement in Kbytes           False
goodsize       49152 Amount of usable physical memory in Mbytes False
mem_exp_factor       Memory expansion factor                    False
size           49152 Total amount of physical memory in Mbytes  False
var_mem_weight       Variable memory capacity weight            False


VERIFICAR <CPU> NO <AIX>
[root@sneaix409:/]# lsdev -Cc processor
proc0  Available 00-00 Processor
proc8  Available 00-08 Processor
proc16 Available 00-16 Processor
proc24 Available 00-24 Processor
proc32 Available 00-32 Processor
proc40 Available 00-40 Processor


VERIFICAR <DISCO> NO <AIX>
[root@sneaix409:/]# inq    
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
/dev/rhdisk2   :EMC     :SYMMETRIX       :5876  :1001bb9008 :    77760000


VERIFICANDO <WWN> DOS DISCOS NO <AIX>
root@dbl0206a6 # for x in 0 1
> do
> lscfg -vl fcs$x | grep Net
> done
        Network Address.............C0507608CD94000C
        Network Address.............C0507608CD94000E
root@dbl0206a6 #


VERIFICAR A QUANTIDADE DE CORS UTILIZADOS NOS AIX.
# lparstat -i | grep cpu


Excluir ou Listar arquivos no AIX com o <FIND>.
root@sneaix314_P8 # find /var/perf/nmon -mtime +180 -exec rm -f {} \;




LISTAR ARQUIVOS <NMON> DENTRO DA ESTRUTURA < /var/opt/intelig/coleta > DE <AGOSTO E SETEMBRO>:
root@dbl0202a9 # ls -la | egrep -v "Sep|Aug" |awk '{print "rm -f "$9}'


EXCLUIR ARQUIVOS <NOMN> DENTRO DA ESTRUTURA < /var/opt/intelig/coleta > DE <AGOSTO> PARA TRAZ:
root@dbl0202a9 # ls -la | egrep -v "Sep|Aug" |awk '{print "rm -f "$9}' |sh -x




STOP/START SERVIÇO < NETWORKER > NO AIX:


Caso você precise iniciar / parar o serviço EMC Networker no AIX, eis o que você precisa fazer!


Parar serviço:
# nsr_shutdown
Parando o serviço: nsrexecd (22347918)
Aguardando serviço: nsrexecd (22347918)
Serviço nsrexecd (22347918) encerrado.


Iniciar serviço:
# / etc / rc.nsr start
ATENÇÃO! É NORMAL QUE O SERVIÇO DO NETWORKER DEMORE DE SUBIR.
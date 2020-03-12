VERIFICANDO SE EXISTE PACOTES INSTALADOS NO [ **SUNOS** ]
<pre><code>root@[oracle_sunos #] pkginfo -x BBsyslng
BBsyslng  Syslog-NG
          (sun4v) 6.0.13</code></pre>
ATENÇÃO! [ **BBsyslng** ] É O NOME DO PACOTE, VERIFICAR O PACOTE CORRETO.

###

***

REALIZANDO UM RESTART EM SERVIÇOS NOS SERVERS [ **SUNOS** ]:
<pre><code>[root@oracle_sunos #] svcadm restart /system/syslog-ng</code></pre>

###

VERIFIQUE SE AQUELE SERVIÇO ESTÁ SENDO EXECUTADO.
<pre><code>[root@oracle_sunos #] svcs -a | grep syslog-ng
online         16:00:09 svc:/system/syslog-ng:default</code></pre>

###

***

VERIFICANDO SE EXISTE REGRA DE FIREWALL LIBERADA NOS SERVIDORES [ **SUNOS** ]
##### LOGAR NO SERVIDOR E CRIAR O SEGUINTE SCRIPT ABAIXO:

<pre><code>root@SOLARIS # vi test_port_bash.sh
# TESTAR SE EXISTE REGRA DE FIREWALL LIBERADA
HOST=$1
PORT=$2
exec 3> /dev/tcp/${HOST}/${PORT}
if [ $? -eq 0 ];then echo "the port $2 is open";else echo "the port $2 is closed";fi</code></pre>

##### CONCEDER PERMISSÃO [G+X] NO SCRIPT ACIMA.
##### EXECUTAR O SCRIPT:
<pre><code>root@SOLARIS # ./test_port_bash.sh sneisilonprd01 2049
the port 2049 is open</code></pre>
##### SAÍDA DO COMANDO ACIMA MOSTRA QUE REGRA DE FIREWALL ESTA LIBERADA.

***




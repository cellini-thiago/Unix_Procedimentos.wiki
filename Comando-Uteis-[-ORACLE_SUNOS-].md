VERIFICANDO SE EXISTE PACOTES INSTALADOS NO [ **SUNOS** ]
<pre><code>root@[oracle_sunos #] pkginfo -x BBsyslng
BBsyslng  Syslog-NG
          (sun4v) 6.0.13</code></pre>
ATENÇÃO! [ **BBsyslng** ] É O NOME DO PACOTE, VERIFICAR O PACOTE CORRETO.

###

REALIZANDO UM RESTART EM SERVIÇOS NOS SERVERS [ **SUNOS** ]:
<pre><code>[root@oracle_sunos #] svcadm restart /system/syslog-ng</code></pre>

###

VERIFIQUE SE AQUELE SERVIÇO ESTÁ SENDO EXECUTADO.
<pre><code>[root@oracle_sunos #] svcs -a | grep syslog-ng
online         16:00:09 svc:/system/syslog-ng:default</code></pre>
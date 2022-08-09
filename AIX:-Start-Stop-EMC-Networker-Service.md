> ### Se você tiver um serviço **EMC Networker** instalado em seu sistema, será necessário seguir as instruções abaixo para parar e iniciar no **AIX**.

1. Validar se o serviço do **NSR** está rodando;
<pre><code>root@aixserver # ps -ef | grep -i nsr
    root  8585274        1   0   Jan 26      - 1366:06 /bin/nsrexecd
    root 11665816 15991012   0 17:35:49  pts/1  0:00 grep -i nsr</code></pre>

<pre><code>root@aixserver # ps -eo ppid,comm | grep "[n]sr"
       1 nsrexecd</code></pre>

2. Executar **STOP** no serviço do **NSR**;
<pre><code>root@aixserver # /bin/nsr_shutdown
Service nsrexecd (16515242) shutdown.
Stopping service: nsrexecd (8585274)
Service nsrexecd (8585274) shutdown.</code></pre>

3. Executar **START** no serviço do **NSR**;
<pre><code>root@aixserver # /etc/rc.nsr start</code></pre>

4. Validar se o serviço do **NSR** está rodando;
<pre><code>root@aixserver # ps -ef | grep -i nsr
    root 10551446        1   0 17:38:29      -  0:00 /bin/nsrexecd
    root  9044274 15991012   0 17:38:37  pts/1  0:00 grep -i nsr</code></pre>

<pre><code>root@aixserver # ps -eo ppid,comm | grep "[n]sr"
       1 nsrexecd</code></pre>

Done!




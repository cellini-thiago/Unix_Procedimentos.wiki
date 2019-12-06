**1. LOGAR NO SERVIDOR [ HP-UX ]**
<pre><code>[root@NAMESERVER ~]# ssh HP_UX_SERVER
Last  successful login for root: Tue Oct 15 21:39:03 BRST3BRDT 2019 on pts/1
Last unsuccessful login for root: Wed Sep 25 16:13:26 BRST3BRDT 2019
Last login: Tue Oct 15 21:39:03 2019 from 10.168.55.15
You have mail.




Value of TERM has been set to "xterm".
WARNING:  YOU ARE SUPERUSER !!</code></pre>

**2. VERIFICAR SE O USUÁRIO EXISTE NO SERVIDOR:**
<pre><code>[root@HP_UX_SERVER #] grep -i [USERNAME] /etc/passwd
USERNAME:*:110:2000:USERNAME,HQ,23236000,:/app/cobranca/home/USERNAME:/usr/bin/sh</code></pre>

**3. REALIZAR O DESBLOQUEIO DO USUÁRIO:**
<pre><code>[root@HP_UX_SERVER #] /usr/lbin/modprpw -k [USER_NAME]</code></pre>

**4. RESETAR A SENHA DO USUÁRIO:**
<pre><code>[root@HP_UX_SERVER #] /usr/lbin/modprpw -x [USER_NAME]
passwd=xxyyzz</code></pre>
**NOTE QUE SERA GERADO UMA SENHA PELO SISTEMA OPERACIONAL.**

Feito!
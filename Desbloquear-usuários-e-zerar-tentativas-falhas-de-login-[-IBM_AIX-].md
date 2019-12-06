**Aix - Desbloquear usuários e zerar tentativas falhas de login**

Em geral, todos os **Unix** possuem características interessantes de administração de
usuários e senhas. No **AIX** em específico, podemos definir quantas tentativas de
login são permitidas para cada usuário antes de debloqueá-lo.

Caso isso ocorra, é necessário desbloqueá-lo e zerar seu contador de login para
que ele tenha permissão de login novamente.

Para tal atividade, podemos utilizar o comando chsec conforme mostrado a seguir:

**Lista tentativas de login sem sucesso:**

<pre><code># lsuser -f [username] |grep unsuccessful_login_count
unsuccessful_login_count=8</code></pre>

**Listar se a conta está bloqueada:**

<pre><code># lsuser -f [username] |grep account_locked
account_locked=true</code></pre>

**Alterar para zero as tenativas falhas de login. Pode-se usar o comando chsec ou chuser:**

<pre><code># chsec -f /etc/security/lastlog -s [username] -a unsuccessful_login_count=0
# chuser unsuccessful_login_count=0 [username]</code></pre>

**Desbloquear o usuário. Pode-se usar o comando chsec ou chuser:**

<pre><code># chsec -f /etc/security/lastlog -s [username] -a account_locked=false
# chuser account_locked=false [username]</code></pre>

**Lista novamente o número de tentativas mal sucessidas e se a conta está desbloqueada:**

<pre><code># lsuser -f [username] |grep unsuccessful_login_count
unsuccessful_login_count=0</code></pre>

<pre><code># lsuser -f [username] |grep account_locked
account_locked=false</code></pre>

Agora o usuário estará apto a logar novamente.
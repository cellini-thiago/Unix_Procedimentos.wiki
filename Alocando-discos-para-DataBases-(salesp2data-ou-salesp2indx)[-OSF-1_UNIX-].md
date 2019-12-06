## Atenção! Se atentar nas bases a serem criadas no servidor:
### [salesp2data] ou [salesp2indx]


1. Logar no servidor:
<pre><code>[root@server01 ~]# ssh serverosf1
Last login: Wed Nov 27 18:10:32 BRST 2019 from server01.internal.com.br
HP Tru64 UNIX V5.1B (Rev. 2650); Wed Oct 24 02:29:43 BRST 2007
Compaq Tru64 UNIX V5.1B (Rev. 2650); Tue Oct 31 00:14:45 BRT 2006
Compaq Tru64 UNIX P5.1B (Rev. 1260); Fri Apr 29 16:35:24 EDT 2005
Compaq Tru64 UNIX V5.1B (Rev. 2650); Sat Jul 15 01:07:09 BRT 2006</code></pre>

2. Navegue até a seguinte estrutura:
<pre><code>[root@osf1/ #] cd /var/tmp</code></pre>

3. Execute um [**syminq**] jogando a saída do mesmo para um arquivo:
<pre><code>[root@osf1/var/tmp #] syminq > syminq.antes</code></pre>

4. Reconhecendo os discos apresentados no servidor pela equipe de [**Storage**]:
<pre><code>[root@osf1/var/tmp #] hwmgr -scan scsi
hwmgr: Scan request successfully initiated</code></pre>

5. Execute novamente o [**syminq**] com a saída do mesmo para um arquivo diferente:
<pre><code>[root@osf1/var/tmp #] syminq > syminq.depois</code></pre>

6. Comparar os dois arquivos gerados acima , para identificar os novos discos:
<pre><code>[root@osf1/var/tmp #] diff syminq.antes syminq.depois
> /dev/rdisk/dsk1395c M(8)   EMC       SYMMETRIX    5874 47024B8000   77760000
> /dev/rdisk/dsk1396c M(8)   EMC       SYMMETRIX    5874 47024C5000   77760000
> /dev/rdisk/dsk1397c M(8)   EMC       SYMMETRIX    5874 47024CD000   77760000
> /dev/rdisk/dsk1398c M(8)   EMC       SYMMETRIX    5874 47024D5000   77760000
> /dev/rdisk/dsk1399c M(8)   EMC       SYMMETRIX    5874 47024DD000   77760000
> /dev/rdisk/dsk1400c M(8)   EMC       SYMMETRIX    5874 47024E5000   77760000
> /dev/rdisk/dsk1401c M(8)   EMC       SYMMETRIX    5874 47024ED000   77760000
> /dev/rdisk/dsk1402c M(8)   EMC       SYMMETRIX    5874 47024F5000   77760000</code></pre>

7. Referencia do ultimo [**FILE SYSTEM**] criado no servidor:
<pre><code>[root@osf1/var/tmp #] df -h
Filesystem                           Size        Used   Available Capacity  Mounted on
salesp2_83_dmn#salesp2data_55         74G         32K         74G     1%    [/salesp2data_55]</code></pre>

8. Execute um [**DF**] grepando um [**FS**] sequencial que não exista no servidor: [EM NOSSO EXEMPLO O **FS** INEXISTENTE É O **/salesp2data_56**]<pre><code>[root@OSF1/var/tmp #] df -h | grep -i /salesp2data_56</code></pre>File System [**/salesp2data_56**] INEXISTENTE.

9. Execute um [**DF**] grepando um [**DOMAIN**] sequencial que não exista no servidor: [EM NOSSO EXEMPLO O **DOMAIN** INEXISTENTE É O **salesp2_84**]<pre><code>[root@OSF1/var/tmp #] df -h | grep -i salesp2_84</code></pre>Domain [**salesp2_84**] INEXISTENTE.

10. Verificar se o disco esta com o status [**LABELED**]
<pre><code>[root@osf1/var/tmp #] disklabel -r dskNAME
  disklabel: Disk /dev/rdisk/dskNAME is unlabeled</code></pre>
Saída do comando acima mostra que o disco não está [**LABELED**]

###

11. Criar [**LABELED**] para o disco
<pre><code>[root@osf1/var/tmp] # disklabel -rw dskNAME</code></pre>

12. Criando [**DOMAIN**]
<pre><code>[root@osf1/var/tmp #] mkfdmn /dev/disk/dskNAME salesp2_84_dmn</code></pre>

13 . Criando o File System
<pre><code>[root@osf1/var/tmp #] mkfset salesp2_84_dmn salesp2data_56</code></pre>

14. Criando [**MOUNT POINT**]
<pre><code>[root@osf1/var/tmp #] mkdir /salesp2data_56</code></pre>

> ### Adicionar o mesmo no [**FSTB**]

15 . Montar o File System
<pre><code>[root@osf1/var/tmp #] mount /salesp2data_56</code></pre>

16 . Entregar o File System para o [**ORACLE9I:DBA**]
<pre><code>[root@osf1/var/tmp #] ls -ld /salesp2data_56
drwxr-xr-x   3 root     system      8192 Nov 27 18:15 /salesp2data_56</code></pre>

17. Alterando permissão
<pre><code>[root@osf1/var/tmp #] chown oracle9i:dba /salesp2data_56</code></pre>

18. Verificando se a permissão foi concedida
<pre><code>[root@osf1/var/tmp #] ls -ld /salesp2data_56
drwxr-xr-x   3 oracle9i dba         8192 Nov 27 18:15 /salesp2data_56</code></pre>

Done!
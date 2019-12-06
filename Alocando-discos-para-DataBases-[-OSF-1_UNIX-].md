1. Logar no servidor:
<pre><code>[root@server01 ~]# ssh serverosf1
Last login: Wed Nov 27 18:10:32 BRST 2019 from server01.internal.com.br
HP Tru64 UNIX V5.1B (Rev. 2650); Wed Oct 24 02:29:43 BRST 2007
Compaq Tru64 UNIX V5.1B (Rev. 2650); Tue Oct 31 00:14:45 BRT 2006
Compaq Tru64 UNIX P5.1B (Rev. 1260); Fri Apr 29 16:35:24 EDT 2005
Compaq Tru64 UNIX V5.1B (Rev. 2650); Sat Jul 15 01:07:09 BRT 2006</code></pre>

2. Navegue até a seguinte estrutura:
<pre><code>[root@osf1/ #] cd /var/tmp</code></pre>

3. Execute um [ **syminq** ] jogando a saída do mesmo para um arquivo:
<pre><code>[root@osf1/var/tmp #] syminq > syminq.antes</code></pre>

4. Reconhecendo os discos apresentados no servidor pela equipe de [ **Storage** ]:
<pre><code>[root@osf1/var/tmp #] hwmgr -scan scsi
hwmgr: Scan request successfully initiated</code></pre>

5. Execute novamente o [ **syminq** ] com a saída do mesmo para um arquivo diferente:
<pre><code>[root@osf1/var/tmp #] syminq > syminq.depois</code></pre>

6. Comparar os dois arquivos gerados acima , para identificar os novos discos:
<pre><code>[root@osf1/var/tmp #] diff syminq.antes syminq.depois
42a43,44
> /dev/rdisk/dsk1395c M(8)   EMC       SYMMETRIX    5874 47024B8000   77760000
> /dev/rdisk/dsk1396c M(8)   EMC       SYMMETRIX    5874 47024C5000   77760000
43a46
> /dev/rdisk/dsk1397c M(8)   EMC       SYMMETRIX    5874 47024CD000   77760000
44a48
> /dev/rdisk/dsk1398c M(8)   EMC       SYMMETRIX    5874 47024D5000   77760000
45a50
> /dev/rdisk/dsk1399c M(8)   EMC       SYMMETRIX    5874 47024DD000   77760000
46a52
> /dev/rdisk/dsk1400c M(8)   EMC       SYMMETRIX    5874 47024E5000   77760000
47a54
> /dev/rdisk/dsk1401c M(8)   EMC       SYMMETRIX    5874 47024ED000   77760000
48a56
> /dev/rdisk/dsk1402c M(8)   EMC       SYMMETRIX    5874 47024F5000   77760000</code></pre>
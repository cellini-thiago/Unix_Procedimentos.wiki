> Da série **LVM (Logical Volume Manager)**, hoje vou tratar de como configurar no **HPUX**. Vai perceber que ele não é muito diferente do Linux, pois o conceito é o mesmo, entretanto para cada **S.O** você tem sua particularidade.

##### 1 – Crie um volume físico
<pre><code>root@hp-ux:/# pvcreate -f /dev/rdisk/disk10
Physical volume “/dev/rdisk/disk10” has been successfully created.
root@hp-ux:/#
root@hp-ux:/# pvcreate -f /dev/rdisk/disk11
Physical volume “/dev/rdisk/disk11” has been successfully created.</code></pre>

##### 2 – Crie um diretório para o volume grupo, mude o “owner” para root:root e de a permissão 775
<pre><code>root@hp-ux:/# mkdir -p /dev/vg_new
root@hp-ux:/# chown root:root /dev/vg_new
root@hp-ux:/# chmod 755 /dev/vg_new</code></pre>

##### 3 – Crie o VG com o commando vgcreate passando as variáveis –s (tamanho físico) nome_vg nome_discos
##### ATENÇÃO! O PARÂMETRO [vgcreate -s 32], REFERE-SE AO TAMANHO DO [PE Size (Mbytes)]. NESSE CASO QUANDO FOR CRIAR O [vg], SETAR UM VALOR ESPECIFICO. PARA CRIAR UM [FS] DE ATE [500GB], SETAR [-s 8] A PARTIR OU ACIMA DE [1TB], SETAR EM [-s 32].
<pre><code>root@hp-ux:/# vgcreate -s 32 vg_new /dev/disk/disk10 /dev/disk/disk11
Volume group “/dev/vg_new” has been successfully created.
Volume Group configuration for /dev/vg_new has been saved in /etc/lvmconf/vg_new.conf</code></pre>
 
##### 4 – Verifique o vg e suas informações com o comando abaixo;</coe></pre>
<pre><code>root@hp-ux:/# vgdisplay -v vg_new
— Volume groups —
VG Name /dev/vg_new
VG Write Access read/write
VG Status available
Max LV 255
Cur LV 0
Open LV 0
Max PV 16
Cur PV 2
Act PV 2
Max PE per PV 6000
VGDA 2
PE Size (Mbytes) 16
Total PE 26
Alloc PE 0
Free PE 26
Total PVG 0
Total Spare PVs 0
Total Spare PVs in use 0

— Physical volumes —
PV Name /dev/disk/disk10
PV Status available
Total PE 13
Free PE 13
Autoswitch On

PV Name /dev/disk/disk11
PV Status available
Total PE 13
Free PE 13
Autoswitch On</code></pre>

##### 5 – Agora vamos criar nosso Logical Volume Manager, execute o comando “lvcreate” com a opção –L especificando o tamanho em MB
##### ATENÇÃO. PARA ENTREGAR TODO O ESPAÇO DO [VG] AO [LVOL], REALIZAR A SEGUINTE CONTA. [Total PE * PE Size (Mbytes)]. COLETE ESSES VALORES ATRAVÉS DO SEGUINTE COMANDO [vgdisplay -v vgNAME].
<pre><code>PE Size (Mbytes)            4
Total PE                    18983</code></pre>
<pre><code>root@hp-ux:/# lvcreate -n lvol_test -L 256 vg_new
Logical volume “/dev/vg_new/lvol_test_S2” has been successfully created with
character device “/dev/vg_new/rlvol_test_S2”.
Logical volume “/dev/vg_new/lvol_test_S2” has been successfully extended.
Volume Group configuration for /dev/vg_new has been saved in /etc/lvmconf/vg_new.conf
root@hp-ux:~# lvdisplay /dev/vg_new/lvol_test
— Logical volumes —
LV Name /dev/vg_new/lvol_test
VG Name /dev/vg_new
LV Permission read/write
LV Status available/syncd
Mirror copies 0
Consistency Recovery MWC
Schedule parallel
LV Size (Mbytes) 256
Current LE 16
Allocated PE 16
Stripes 0
Stripe Size (Kbytes) 0
Bad block on
Allocation strict
IO Timeout (Seconds) default

Seen ad many times
Not relevant
Offensive
Covers content
Broken
REPORT THIS AD</code></pre>

##### 6 – Formate o LV
<pre><code>root@hp-ux:/# newfs -F vxfs -o largefiles /dev/vg_new/rlvol_test
version 7 layout
393216 sectors, 393216 blocks of size 1024, log size 1024 blocks
largefiles supported</code></pre>

##### 7 – Criar ponto de montagem e montar o filesystem;
<pre><code>root@hp-ux:/# mkdir /data
root@hp-ux:/# mount /dev/vg_new/lvol_test /data</code></pre> 

##### Pronto! Agora já sabemos como criar LVM em Linux e HPUX.
##### Done!
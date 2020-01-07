### Maximum allocation for logical volume [lv_transf] is 512

* **Verificar o File System a ser estendido**:
<pre><code>[root@AIX] # df -g /SEDS/data/transformation/
Filesystem    GB blocks      Free %Used    Iused %Iused Mounted on
/dev/lv_transf     52.88     44.82   16%      355     1% /SEDS/data/transformation</code></pre>

##### Algumas vezes ao tentar aumentar um File System no [**AIX**], aparece a mensagem abaixo:

<pre><code>[root@AIX] # chfs -a size=+26G /SEDS/data/transformation
0516-787 extendlv: [Maximum allocation for logical volume lv_transf is 512].</code></pre>

##### Isso ocorre porque o [lvol] tem um valor máximo de logical partitions [(LP)], que seria excedido com o aumento. Hoje o limite é de [512 LPs]. Como cada [LP] tem [128 mb], o limite do [lvol] seria de [64GB]:

<pre><code>[root@AIX] # lslv lv_transf
LOGICAL VOLUME:     lv_transf              VOLUME GROUP:   vg_seds
LV IDENTIFIER:      0007f1ba0000d4000000012f2b8ecce7.15 PERMISSION:     read/write
VG STATE:           active/complete        LV STATE:       opened/syncd
TYPE:               jfs2                   WRITE VERIFY:   off
MAX LPs:            512                    PP SIZE:        128 megabyte(s)
COPIES:             1                      SCHED POLICY:   parallel
LPs:                423                    PPs:            423
STALE PPs:          0                      BB POLICY:      relocatable
INTER-POLICY:       maximum                RELOCATABLE:    yes
INTRA-POLICY:       center                 UPPER BOUND:    64
MOUNT POINT:        /SEDS/data/transformation LABEL:          /SEDS/data/transformation
MIRROR WRITE CONSISTENCY: on/ACTIVE
EACH LP COPY ON A SEPARATE PV ?: yes
Serialize IO ?:     NO
INFINITE RETRY:     no</code></pre>

##### Esse valor pode ser alterado online com o comando [chlv]:
<pre><code>[root@AIX] # chlv -x 1024 lv_transf</code></pre>

<pre><code>[root@AIX] # lslv lv_transf
LOGICAL VOLUME:     lv_transf              VOLUME GROUP:   vg_seds
LV IDENTIFIER:      0007f1ba0000d4000000012f2b8ecce7.15 PERMISSION:     read/write
VG STATE:           active/complete        LV STATE:       opened/syncd
TYPE:               jfs2                   WRITE VERIFY:   off
MAX LPs:            1024                   PP SIZE:        128 megabyte(s)
COPIES:             1                      SCHED POLICY:   parallel
LPs:                423                    PPs:            423
STALE PPs:          0                      BB POLICY:      relocatable
INTER-POLICY:       maximum                RELOCATABLE:    yes
INTRA-POLICY:       center                 UPPER BOUND:    64
MOUNT POINT:        /SEDS/data/transformation LABEL:          /SEDS/data/transformation
MIRROR WRITE CONSISTENCY: on/ACTIVE
EACH LP COPY ON A SEPARATE PV ?: yes
Serialize IO ?:     NO
INFINITE RETRY:     no</code></pre>
##### Note que o [MAX LPs] foi alterado de [512] para [1024].

* Feito isso, o File System pode ser aumentado:

<pre><code>[root@AIX] # chfs -a size=+26G /SEDS/data/transformation
Filesystem size changed to 165412864
Inlinelog size changed to 316 MB.</code></pre>

<pre><code>[root@AIX] # df -g /SEDS/data/transformation/
Filesystem    GB blocks      Free %Used    Iused %Iused Mounted on
/dev/lv_transf     78.88     70.71   11%      355     1% /SEDS/data/transformation</code></pre>

##### File System [/SEDS/data/transformation] estendido com sucesso!

Done!


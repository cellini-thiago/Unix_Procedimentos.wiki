### Alocando discos para File Systems no Tru64

###

> Apos [**Storage_Teams**] alocar os discos, executar procedimento abaixo:

###

* Executar um [**syminq.antes**], salvando o mesmo em um arquivo:
<pre><code>[root@tru64] # syminq > syminq.antes</code></pre>

* Reconhecer os discos no servidor:
<pre><code>[root@stru64] # hwmgr -scan scsi
hwmgr: Scan request successfully initiated</code></pre>

* Após comando acima para reconhecer os discos, execute um [**syminq.depois**], salvando o mesmo em um arquivo:
<pre><code>[root@tru64] # syminq > syminq.depois</code></pre>

* Comparar os dois arquivos > [**syminq.antes** & **syminq.depois**] para identificar os discos apresentados no servidor:
<pre><code>[root@tru64] # diff syminq.antes syminq.depois
58a59
> /dev/rdisk/dsk2016c        EMC       SYMMETRIX    5874 1001687008  209715840</code></pre>

* Verificar se os discos estão com o status [**LABELED**]
<pre><code>[root@tru64] # disklabel -r dsk2016c
  disklabel: Disk /dev/rdisk/dsk2016c is unlabeled</code></pre>
#### Saída do comando acima mostra que os discos não estão com status [**LABELED**]

* Identificar o [**HWID**] dos discos:
<pre><code>[root@tru64] # hwmgr -show scsi
        SCSI                DEVICE    DEVICE  DRIVER NUM  DEVICE FIRST
 HWID:  DEVICEID HOSTNAME   TYPE      SUBTYPE OWNER  PATH FILE   VALID PATH
-------------------------------------------------------------------------
  512:  54       server_name  disk      none    2      2    dsk1065 [7/1/2]
  513:  55       server_name  disk      none    2      2    dsk1066 [7/1/3]
  514:  62       server_name  disk      none    2      2    dsk1067 [7/1/4]
  815:  8        server_name  disk      none    0      2    dsk2016 [3/0/67]</code></pre>

* Grepar o disco sem a letra [**c**]:
<pre><code>[root@tru64] # hwmgr -show scsi | grep dsk2016
  815:  8        snedigj11  disk      none    0      2    dsk2016 [3/0/67]</code></pre>
[**HWID**] do disco [**dsk2016**] é o [**815**].

* Verificar o status dos discos:
<pre><code>[root@tru64] # hwmgr -show scsi -full -id 815

        SCSI                DEVICE    DEVICE  DRIVER NUM  DEVICE FIRST
 HWID:  DEVICEID HOSTNAME   TYPE      SUBTYPE OWNER  PATH FILE   VALID PATH
-------------------------------------------------------------------------
  815:  8        name_server  disk      none    0      2    dsk2016 [3/0/67]

      WWID:01000010:6000-0970-0002-9260-0010-5330-3136-3837

      BUS   TARGET  LUN   PATH STATE
      ---------------------------------
      3     0       67    valid
      7     1       67    valid</code></pre>

* Criar [**LABELED**] para o disco:
<pre><code>[root@tru64] # disklabel -rw dsk2016c</code></pre>

* Verificar se os discos estão com o status [**LABELED**]
<pre><code>[root@tru64] # disklabel -r dsk2016c
# /dev/rdisk/dsk2016c:
type: SCSI
disk: SYMMETRIX
label:
flags:
bytes/sector: 512
sectors/track: 128
tracks/cylinder: 15
sectors/cylinder: 1920
cylinders: 21846
sectors/unit: 419431680
rpm: 5400
interleave: 1
trackskew: 0
cylinderskew: 0
headswitch: 0           # milliseconds
track-to-track seek: 0  # milliseconds
drivedata: 0

8 partitions:
#            size       offset    fstype  fsize  bsize   cpg  # ~Cyl values
  a:       131072            0    unused      0      0        #      0 - 68*
  b:       262144       131072    unused      0      0        #     68*- 204*
  c:    419431680            0    unused      0      0        #      0 - 218453
  d:            0            0    unused      0      0        #      0 - 0
  e:            0            0    unused      0      0        #      0 - 0
  f:            0            0    unused      0      0        #      0 - 0
  g:    209519232       393216    unused      0      0        #    204*- 109329*
  h:    209519232    209912448    unused      0      0        # 109329*- 218453</code></pre>
#### Saída do comando acima mostra que o disco esta com status [**LABELED**].

* Listar o [**File System**] a ser estendido:
<pre><code>[root@tru64] # df -h /conv55
Filesystem                  Size        Used   Available Capacity  Mounted on
conv55_01_dmn#conv55        371G        260G        110G    71%    /conv55</code></pre>
#### Em nosso exemplo o [**File System**] a ser alterado será o [**/conv55**].

* Verificar o status e os discos dentro do [**DOMAIN - conv55_01_dmn**] 
<pre><code>[root@tru64] # showfdmn -k conv55_01_dmn

               Id              Date Created  LogPgs  Version  Domain Name
43a98819.00040a59  Wed Dec 21 14:51:37 2005     512        4  conv55_01_dmn

  Vol    1K-Blks        Free  % Used  Cmode  Rblks  Wblks  Vol Name
   1     9720000     2511736     74%     on    256    256  /dev/disk/dsk2002c
   2     9720000     6328520     35%     on    256    256  /dev/disk/dsk2003c
   3     9720000     2806776     71%     on    256    256  /dev/disk/dsk2005c
   4L   77760000    21968640     72%     on    256    256  /dev/disk/dsk1065c
   5     9720000     1764528     82%     on    256    256  /dev/disk/dsk1097c
   6     9720000     5346616     45%     on    256    256  /dev/disk/dsk1098c
   7     9720000     4135104     57%     on    256    256  /dev/disk/dsk2004c
   8     9720000     4746264     51%     on    256    256  /dev/disk/dsk2009c
   9     9720000     4753992     51%     on    256    256  /dev/disk/dsk2010c
  10    77760000    23089072     70%     on    256    256  /dev/disk/dsk2012c
  11    77760000    18647032     76%     on    256    256  /dev/disk/dsk2014c
  12    77760000    19440624     75%     on    256    256  /dev/disk/dsk2015c
      ----------  ----------  ------
       388800000   115538904     70%</code></pre>

* Estendendo o [**File System - /conv55**]:
<pre><code>[root@tru64] # addvol dsk2016c conv55_01_dmn</code></pre>

* Verificar novamente o status e os discos dentro do [**DOMAIN - conv55_01_dmn**], pós extensão do [**File System - /conv55**]:
<pre><code>[root@tru64] # showfdmn -k conv55_01_dmn

               Id              Date Created  LogPgs  Version  Domain Name
43a98819.00040a59  Wed Dec 21 14:51:37 2005     512        4  conv55_01_dmn

  Vol    1K-Blks        Free  % Used  Cmode  Rblks  Wblks  Vol Name
   1     9720000     2511736     74%     on    256    256  /dev/disk/dsk2002c
   2     9720000     6328520     35%     on    256    256  /dev/disk/dsk2003c
   3     9720000     2806776     71%     on    256    256  /dev/disk/dsk2005c
   4L   77760000    21968000     72%     on    256    256  /dev/disk/dsk1065c
   5     9720000     1711408     82%     on    256    256  /dev/disk/dsk1097c
   6     9720000     5346616     45%     on    256    256  /dev/disk/dsk1098c
   7     9720000     4135104     57%     on    256    256  /dev/disk/dsk2004c
   8     9720000     4746264     51%     on    256    256  /dev/disk/dsk2009c
   9     9720000     4753992     51%     on    256    256  /dev/disk/dsk2010c
  10    77760000    23089072     70%     on    256    256  /dev/disk/dsk2012c
  11    77760000    18647032     76%     on    256    256  /dev/disk/dsk2014c
  12    77760000    19440624     75%     on    256    256  /dev/disk/dsk2015c
  13   209715840   209712576      0%     on    256    256  /dev/disk/dsk2016c
      ----------  ----------  ------
       598515840   325197720     46%</code></pre>

* Atualizar todos discos dentro do [**DOMAIN - conv55_01_dmn**]:
<pre><code>[root@tru64] # balance conv55_01_dmn
balance: Balancing domain 'conv55_01_dmn'
balance: Balanced domain 'conv55_01_dmn'</code></pre>
#### Atenção!! Execução do comando acima demora para finalizar, aguardar ate o fim do processo!

* Validar se o [**File System - /conv55**] foi estendido:
<pre><code>[root@tru64] # df -h /conv55
Filesystem                  Size        Used   Available Capacity  Mounted on
conv55_01_dmn#conv55        571G        270G        301G    48%    /conv55</code></pre>
#### Saída do comando acima mostra que o [**File System - /conv55**] foi estendido com êxito!

Done!


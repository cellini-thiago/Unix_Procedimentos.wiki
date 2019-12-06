
CRIAR ARQUIVO "**oldpv**" ANTES DE SOLICITAR DISCO A EQUIPE DE **STORAGE**

<pre><code>root@AIX # lspv > oldpv</code></pre>

EXECUTAR PROCEDIMENTO ABAIXO APOS "**STORAGE**" ALOCAR O DISCO

RECONHECER OS DISCOS ALOCADOS PELA EQUIPE DE "**STORAGE**":

<pre><code>root@AIX # cfgmgr -v</code></pre>

CRIAR ARQUIVO "**newpv**"

<pre><code>root@AIX # lspv > newpv</code></pre>

COMPARAR OS ARQUIVOS "**oldpdv/newpdv**":

<pre><code>root@AIX # diff oldpv newpv
12a13
> hdisk22         none</code></pre> 

VERIFICAR SE CRIOU UM "**HDISKXX**" NOVO:

<pre><code>root@AIX # lspv |grep -i hdisk22 |grep -i none
hdisk22         none                                None</code></pre>

LISTAR TODOS DISCOS, O DISCO ALOCADO. ATENÇÃO! SEMPRE SERA O ULTIMO DISCO:

<pre><code>root@AIX # lspv
hdisk2          0000000000000000                    vg_NAME          active
hdisk5          0000000000000000                    vg_NAME          active
hdisk6          0000000000000000                    vg_NAME          active
hdisk7          0000000000000000                    vg_NAME          active
hdisk9          0000000000000000                    vg_NAME          active
hdisk10         0000000000000000                    vg_NAME          active
hdisk11         0000000000000000                    vg_NAME          active
hdisk12         0000000000000000                    vg_NAME          active
hdisk21         0000000000000000                    vg_NAME          active
hdisk25         0000000000000000                    vg_NAME          active
hdisk26         0000000000000000                    vg_NAME          active
hdisk27         0000000000000000                    vg_NAME          active
hdisk22         none                                None</code></pre>

VERIFICANDO TAMANHO DO DISCO ALOCADO:

<pre><code>root@AIX # bootinfo -s hdiskxx</code></pre>

ESTENDENDO O "**VG**":

<pre><code>root@AIX # extendvg vg_ctto_01 hdisk22
0516-1254 extendvg: Changing the "PVID" in the "ODM"</code></pre>

VERIFICAR SE FOI CRIADO O "**PVID**" NO "**hdiskXX**" E SE O MESMO ESTA COM O STATUS "**active**":

<pre><code>root@AIX # lspv
hdisk2          0000000000000000                    rootvg       active
hdisk5          0000000000000000                    vg_NAME      active
hdisk6          0000000000000000                    vg_NAME      active
hdisk7          0000000000000000                    vg_NAME      active
hdisk9          0000000000000000                    vg_NAME      active
hdisk10         0000000000000000                    vg_NAME      active
hdisk11         0000000000000000                    vg_NAME      active
hdisk12         0000000000000000                    vg_NAME      active
hdisk21         0000000000000000                    vg_NAME      active
hdisk25         0000000000000000                    vg_NAME      active
hdisk26         0000000000000000                    vg_NAME      active
hdisk27         0000000000000000                    vg_NAME      active
hdisk22         0000000000000000                    vg_NAME      active</code></pre>

VERIFICAR SE O "**VG**" FOI ESTENDIDO: "**FREE PPs**":

<pre><code>root@AIX # lsvg vg_NAME
VOLUME GROUP:       vg_NAME                  VG IDENTIFIER:  0000000000000000000000000000
VG STATE:           active                   PP SIZE:        256 megabyte(s)
VG PERMISSION:      read/write               TOTAL PPs:      2846 (728576 megabytes)
MAX LVs:            512                      FREE PPs:       665 (170240 megabytes)
LVs:                14                       USED PPs:       2181 (558336 megabytes)
OPEN LVs:           14                       QUORUM:         6 (Enabled)
TOTAL PVs:          11                       VG DESCRIPTORS: 11
STALE PVs:          0                        STALE PPs:      0
ACTIVE PVs:         11                       AUTO ON:        yes
MAX PPs per VG:     130048
MAX PPs per PV:     2032                     MAX PVs:        64
LTG size (Dynamic): 1024 kilobyte(s)         AUTO SYNC:      no
HOT SPARE:          no                       BB POLICY:      relocatable
PV RESTRICTION:     none                     INFINITE RETRY: no
DISK BLOCK SIZE:    512                      CRITICAL VG:    no</code></pre>

VERIFICAR SE O "**hdiskXX**" FOI ATRELADO AO "**VG**" **OBS. -> NUMERAÇÕES 128..128..127..128..128 SIGNIFICA QUE É UM DISCO NOVO**

<pre><code>root@AIX # lsvg -p vg_NAME
vg_NAME:
PV_NAME           PV STATE          TOTAL PPs   FREE PPs    FREE DISTRIBUTION
hdisk10           active            199         0           00..00..00..00..00
hdisk22           active            639         639         128..128..127..128..128
hdisk26           active            148         0           00..00..00..00..00
hdisk27           active            296         26          00..00..00..00..26
hdisk21           active            79          0           00..00..00..00..00
hdisk9            active            199         0           00..00..00..00..00
hdisk11           active            199         0           00..00..00..00..00
hdisk25           active            296         0           00..00..00..00..00
hdisk6            active            296         0           00..00..00..00..00
hdisk12           active            199         0           00..00..00..00..00
hdisk5            active            296         0           00..00..00..00..00</code></pre>
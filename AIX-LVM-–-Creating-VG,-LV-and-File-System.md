## AIX LVM – Creating VG, LV and File System

> ### Em detalhes, informações práticas sobre a criação de um grupo de volumes, volume lógico e sistema de arquivos. Em muitos projetos, eles costumavam fornecer o tamanho da partição física e os usos do sistema de arquivos, se não fossem baseados na experiência do administrador UNIX usado para criar um sistema de arquivos.

* STEP 0:- Verifique o disco livre disponível no sistema usando o comando lspv. De acordo com nosso plano, hdisk0 é um disco livre, podemos usar esse disco para criar um grupo de volumes.

![http://www.unixdcbees.com/wp-content/uploads/2015/07/1.png](http://www.unixdcbees.com/wp-content/uploads/2015/07/1.png)

* STEP 1:- Verifique o grupo de volumes ativo em seu sistema executando o comando lsvg –o, isso é para verificar o nome do grupo de volumes existente para evitar nomes duplicados. No entanto, o grupo de volumes não pode ser criado com um nome de grupo de volumes existente.

![http://www.unixdcbees.com/wp-content/uploads/2015/07/2.png](http://www.unixdcbees.com/wp-content/uploads/2015/07/2.png)

* STEP 2:- Crie um grupo de volumes usando o comando mkvg junto com os switches.

![http://www.unixdcbees.com/wp-content/uploads/2015/07/3.png](http://www.unixdcbees.com/wp-content/uploads/2015/07/3.png)

### y —— Significa nome do grupo de volume ( Con_vg é o nome do grupo de volume)
### s —— Representa o tamanho da partição física (512 é o tamanho de cada partição física)
### hdisk0 —– É um disco real usado para criar um grupo de volumes.

> #### Depois de inserir o comando, podemos ver alguns erros, existe a possibilidade de este hdisk0 ter sido usado para qualquer outra finalidade que não esteja sendo formatada e atribuída ao seu servidor. Como administrador do sistema operacional, você deve garantir que isso não faça parte de nenhum grupo de volumes ou que qualquer outro dispositivo de caractere esteja associado a ele. Você pode verificar essas coisas no diretório /dev/.

* STEP 3:- O material acima foi validado e o hdisk0 não faz parte de nenhum grupo de volume e não possui nenhum dispositivo de caractere associado. É claro que podemos usar a opção de força para adicionar um volume físico ao grupo de volumes.

![http://www.unixdcbees.com/wp-content/uploads/2015/07/4.png](http://www.unixdcbees.com/wp-content/uploads/2015/07/4.png)

**Se não dermos nenhuma opção, o comando –B,-S option mkvg cria por padrão um grupo de volume normal.**

* STEP 4:- Podemos verificar o grupo de volumes recém-criado por meio do comando lsvg –o e validado por meio do comando lspv mostra que hdidk0 faz parte de Con_vg.

![http://www.unixdcbees.com/wp-content/uploads/2015/07/5.png](http://www.unixdcbees.com/wp-content/uploads/2015/07/5.png)
![http://www.unixdcbees.com/wp-content/uploads/2015/07/6.png](http://www.unixdcbees.com/wp-content/uploads/2015/07/6.png)

* STEP 5:- Verifique os atributos do grupo de volumes Con_vg usando o comando lsvg

**Sintaxe: - lsvg [Nome do grupo de volumes]**

![http://www.unixdcbees.com/wp-content/uploads/2015/07/7.png](http://www.unixdcbees.com/wp-content/uploads/2015/07/7.png)

* STEP 6:- Crie um volume lógico (lv) de Con_vg e o tamanho de 10 GB (no comando abaixo, no final, 20 foi fornecido, o que indica que 20 PP e Con_vg cada tamanho de PP é de 512 MB) usando o comando mklv

![http://www.unixdcbees.com/wp-content/uploads/2015/07/9.png](http://www.unixdcbees.com/wp-content/uploads/2015/07/9.png)

### y —– Nome do Volume Lógico
### t —— Tipo do volume lógico

* STEP 7:- Verifique o Volume Lógico recém-criado através de lsvg –l [volume group name]

![http://www.unixdcbees.com/wp-content/uploads/2015/07/10.png](http://www.unixdcbees.com/wp-content/uploads/2015/07/10.png)

* STEP 8:- Verifique os atributos do Volume Lógico através de lslv [Nome do Volume Lógico]

![http://www.unixdcbees.com/wp-content/uploads/2015/07/10-.png](http://www.unixdcbees.com/wp-content/uploads/2015/07/10-.png)

* STEP 9:- Verifique o grupo de volumes para validar a alocação.

![http://www.unixdcbees.com/wp-content/uploads/2015/07/11.png](http://www.unixdcbees.com/wp-content/uploads/2015/07/11.png)

* STEP 10:- Verifique os pontos de montagem existentes em seu sistema.

![http://www.unixdcbees.com/wp-content/uploads/2015/07/12.png](http://www.unixdcbees.com/wp-content/uploads/2015/07/12.png)

* STEP 11:- Crie um sistema de arquivos usando um volume lógico recém-criado. Crfs é a sintaxe para criar um sistema de arquivos.

![http://www.unixdcbees.com/wp-content/uploads/2015/07/13.png](http://www.unixdcbees.com/wp-content/uploads/2015/07/13.png)

### v —— Tipo ou versão do sistema de arquivos
### d —— Nome do dispositivo ou nome do volume lógico
### m —– Nome do ponto de montagem ou do sistema de arquivos
### A —— A montagem automática é sim, após a reinicialização do servidor, o FS é montado automaticamente
### p ——- A permissão é ler e escrever

* STEP 12:- Verifique o sistema de arquivos criado através de lsvg –l [vgname] , o status seria como sincronizado fechado.

![http://www.unixdcbees.com/wp-content/uploads/2015/07/14.png](http://www.unixdcbees.com/wp-content/uploads/2015/07/14.png)

* STEP 13:- Monte o sistema de arquivos através da montagem [Nome do sistema de arquivos]

![http://www.unixdcbees.com/wp-content/uploads/2015/07/16.png](http://www.unixdcbees.com/wp-content/uploads/2015/07/16.png)

* STEP 14:- Após a montagem, agora o ponto de montagem está pronto para a operação de leitura e gravação.

![http://www.unixdcbees.com/wp-content/uploads/2015/07/17.png](http://www.unixdcbees.com/wp-content/uploads/2015/07/17.png)

* STEP 15:- Após a montagem, você pode validar através do comando df –g, esta entrada FS teria sido adicionada automaticamente ao arquivo /etc/filesystems.

![http://www.unixdcbees.com/wp-content/uploads/2015/07/18.png](http://www.unixdcbees.com/wp-content/uploads/2015/07/18.png)

* STEP 16:- Se você pudesse verificar o atributo do lv você poderia ver que o nome LABEL aparece como /TEST , você não poderia encontrar isso antes de montar o FS.

![http://www.unixdcbees.com/wp-content/uploads/2015/07/19.png](http://www.unixdcbees.com/wp-content/uploads/2015/07/19.png)

Done!

#### MAIS PROCEDIMENTOS DE AIX;
[https://www.unixdcbees.com/](https://www.unixdcbees.com/)
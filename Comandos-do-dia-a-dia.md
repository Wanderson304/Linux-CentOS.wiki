
**Comandos do dia a dia** 

Associado a [Gestão de Pastas e Arquivos](https://github.com/Wanderson304/Linux-CentOS/wiki/Gest%C3%A3o-de-Pastas-e-Arquivos) <br>

[Como usar o comando wget do Linux](https://www.hostgator.com.br/blog/como-usar-o-comando-wget-do-linux/?gad_source=1&gbraid=0AAAAAD5rgDYT6kjJWH7529GOzi_KI6aQX&gclid=CjwKCAjw-qi_BhBxEiwAkxvbkEduuy-DPXE-kWHMD77Wuw7hqryOQMbryI_f4k9seHjNijp-dQ4kWRoC8f8QAvD_BwE) <br>
[Lista de comandos essenciais do Linux](https://www.linkedin.com/posts/neelcshah_devops-cloud-nsd-activity-7308189940104814593-_5zV?utm_source=share&utm_medium=member_desktop&rcm=ACoAABqKUYEBO8NPZt0ea8wSQhKXlrVQhQ5Qf-o) <br>
[grep – Encontre trechos de código no terminal do Linux](https://tecnoblog.net/responde/grep-tutorial-linux-codigo/) <br>
[Comando grep no Linux (filtra dados) [Guia Básico]](https://www.certificacaolinux.com.br/comando-linux-grep/) <br>
[Dominando o comando Grep no Linux/Unix: Um tutorial para iniciantes](https://www.digitalocean.com/community/tutorials/grep-command-in-linux-unix) <br>
[Como usar o comando grep no Linux (com exemplos)](https://www.hostinger.com.br/tutoriais/comando-grep-linux) <br>

**Obs:**<br>

         Os comandos a seguir devem ser executados no Prompt de Comando da instância.<br>
         Os dados em colchetes devem ser alterados para seu contexto atual.
         Os traços (--) não faz parte dos comandos <br>
         Ctrl (Direito) + F, saí do modo escalonado <br>

[CentOS 7 - Guia prático pós-instalação](https://www.vivaolinux.com.br/artigo/CentOS-7-Guia-pratico-pos-instalacao)<br>
[Como excluir arquivos e diretórios no terminal Linux](https://www.delftstack.com/pt/howto/linux/how-to-delete-files-and-directories-in-linux-terminal/#:~:text=Podemos%20excluir%20Arquivos%20e%20Diret%C3%B3rios,ser%20utilizados%20para%20excluir%20diret%C3%B3rios.) <br>

**ATUALIZAR SISTEMA**

- Verificar se há atualizações<br>
-- yum update <br>

- Aplicar as atualizações<br>
-- yum install epel* -y <br>
-- yum upgrade <br>

- Exibir arquivos e diretórios e suas características. <br>
-- ls -l [Saiba mais](https://canaltech.com.br/linux/entendendo-e-configurando-permissoes-de-arquivos-e-pastas-no-linux/) <br>

- Exibir arquivos ocultos <br>
-- ls -a (arquivos ocultos inian com o ponto Ex: .bash)

- Executando ls -l + ls -a <br>
-- ls -la <br>

- Exibir arquivos de um diretório especifico <br>
-- ls -l /[Caminhp_da_pas_ou_diretório] <br>

- Exibir o tamanho dos arquivos em k, kb e GB <br>
-- ls -lh /[var]/ <br>

- Exibir arquivos: diretórios principais e subdiretórios <br>
-- ls -lR /[Nome_do_diretório] <br>

- Exibir arquivos de um diretório em ordem alfabética <br>
-- ls -lhs

- Significado das cores dos arquivos

-- Verde: Executável <br>
-- Azul Oceano: Link. Arquivos linkados <br>
-- Azul escuro: Diretório <br>
-- Vermelho: Arquivos compactados <br>
-- Cinza: Arquivos padrões do sistema <br>
-- Amarelo: Arquivos especiais - Endereçamento de Hardware <br>
-- Roxo: Arquivos de imagem e vídeos <br>
-- Laranja: Arquivo de pipi (Executa dois processos) <br>

**Arquivos e Diretórios** <br>

[Saiba mais aqui](https://www.udemy.com/course/terminal-linux-do-zero-ao-gerenciamento-de-redes/learn/lecture/8439240#overview) <br>

- Criar um arquivo <br>
-- touch [nome_do_arquivo] <br>

- Abrir um diretório<br>
-- CD /[Diretorio_ou_pasta] <br>

- Abrir uma pasta<br>
-- CD [Pasta] <br>

- Voltar para o diretório de inicio <br>
-- CD <br>

- Exibir o diretório onde o usuário está <br>
-- PWD <br>

- Criar um diretório <br>
-- mkdir [Nome_da_pasta] <br>

- Remover um diretório vazio <br>
  Obs: rmdir remove apenas diretórios vazios <br>
-- rmdir [Nome_do_diretório] <br>

- Remover um diretório vazio <br>
  -d força a remoção <br>
-- rm -d [diretório] <br>
-- ou  
-- rm -rf [diretório]

- Remover um diretório com arquivos <br>
  -r força a remoção <br>
-- rm -r [diretório] <br>

- Cópia um arquivo de um diretório para o diretório atual que que você está <br>
  O caminho /var/log/messages é o local da onde o arquivo será copiado. <br>
  O ponto no final significa o diretório atual em que você está <br>
-- cp [/var/log/messages] .  <br>

- Cópia pastas e diretórios para o diretório atual que que você está <br>
  O paramento -r indica que os subdiretórios serão copiados. <br>
-- cd -r [/usr/share/doc/] . <br>

- Listar os arquivos e diretórios na ordem crescente<br>
-- ls

- Listar os arquivos e diretórios na ordem crescente <br>
-- ls -a   <br>

- Listar os arquivos, diretórios e permissionamento na ordem crescente <br>
-- ls -a -ls <br>

Listar os arquivos e diretórios na ordem decrescente <br>
-- ls -ltr  <br>

**Mover arquivos**

- Mover uma pasta para o diretório atual<br>
-- mv /home/[aula2] .cd

- Renomear uma arquivo, pasta ou diretório <br>
-- Obs: É preciso está dentro do diretório onde os arquivos serão renomeados. <br>
-- mv [nome_antigo] [novo_nome] <br>

- Exibir data do sistema <br>
-- date <br>

- Exibir data do sistema formatada Dia-Mês-Ano [Saiba Mais](https://www.vivaolinux.com.br/artigo/Trabalhando-com-datas-no-Linux)<br>
-- date +%d-%m-%y <br>

- Alterar a hora do sistema <br>
-- date -s "[02:51]" <br>

- Alterar a data do sistema <br>
-- date -s "[aaaa-mm-dd]" <br>

- Exibir calendariao atual <br>
-- cal <br>

- Exibir calendário mês e ano especifico <br>
-- cal [7] [ano] <br>

- Exibir calendário completo em formato de dias do ano<br>
-- cal -j [2018] <br>

**Verificação memoria e espaço em disco**

- Exibir uso de memoria <br>
-- free <br>

- Exibir espaço em disco em bytes<br>
-- df <br>

- Exibir espaço em disco em MB<br>
-- df -h <br>

- Exibir o espaço em disco usado por cada diretório <br>
-- du -h <br>

- Exibir o espaço em disco usado apenas do opt<br>
-- du -h opt /opt<br>

**Comandos de atalho do Shell**

- Ir para o inicio da linha do cmd <br>
-- Ctrl + A 

- Ir para o final da linha do cmd <br>
-- Ctrl + E 

- Aproximar a letra da direita a letra da esquerda. <br>
-- O curso deve está posicionado embaixo da letra da esquerda. <br>
-- Ctrl + E <br>

- Enter <br>
-- Ctrl + J <br>

- Alto completar dos últimos comandos digitados <br>
-- Ctrl + R <br> 

- Verificar se uma aplicação está instalada <br>
-- rpm -qa | grep ssh <br>

- Forçar a exclusão de pasta e não perguntar: rmdir [diretório] <br>
- Vizualizar arquivo: cat [nome_do_arquivo] <br>
- Enviar a saída do cat para um novo arquivo: cat arquivo.txt > novo_arquivo.txt <br>
- Renomear arquivo: mv arquivo.txt novo_nome.txt <br>
- Listar todos os arquivos e pastas de uma pasta, incluindo ocultos: ls -al <br>


**COMANDOS DE ADMINISTRAÇÃO** <br>

[tail](http://www.bosontreinamentos.com.br/linux/comando-tail-mostrar-o-final-de-um-arquivo-de-texto-no-linux/) - Mostrar o final de um arquivo de texto no Linux<br>

**Cmando de busca/consultas** <br>

[Saiba mais](https://www.udemy.com/course/terminal-linux-do-zero-ao-gerenciamento-de-redes/learn/lecture/8439626#overview) <br> 

**Gerênciar Serviços** <br>

- Iniciar serviço [Saiba mais](https://www.hardware.com.br/tutoriais/entendendo-como-linux-funciona/ativando-desativando-servicos.html)<br>
-- sudo systemctl start [service_name] <br>

- Parar serviço [Saiba mais](https://www.hardware.com.br/tutoriais/entendendo-como-linux-funciona/ativando-desativando-servicos.html)<br>
-- sudo systemctl stop [service_name] <br>


















**Programas**

[Básico sobre pacotes](https://www.udemy.com/course/terminal-linux-do-zero-ao-gerenciamento-de-redes/learn/lecture/8606162#overview) <br>
[????]() <br>

Listar todos os programas instalados 
- rpm -qa

Listar todos os programas instalados 
- dnf module list

Listar/pesquisar um programa especifico
- dnf module list nome_programa

Pesquisar por algum programa ou pacote instalado  <br>
- rpm -qa | grep [Nome ou parte do nome de um programa] <br>
[[Exe:]] rpm -qa| grep docker

Pesquisar por algum programa ou pacote dpkg  <br>
- dpkg -l "*nome do pacote*"

Remover um programa no modo Full
- yum remove [nome]* 
- yum -y remove php* - [[y remove sem fazer perguntas]] 
- yum purge [nome do programa] - remove todo o pacote da raiz do sistema
- yum autoremove - remover pacotes que não estão sendo mais usados 

**Pacotes**

[Como verificar e listar pacotes instalados no CentOS Linux](https://www.cyberciti.biz/faq/check-list-installed-packages-in-centos-linux/)  <br>
[????]() <br>

Pesquisar pacotes na internet: yum search [Nome do pacote]

**Outros**

Verificar se um programa está instalado
- witch nome_programa <br>

**Erros**

Erro: Impossível de encontrar uma correspondência <br>
Solução: <br>
# Instale o repositório EPEL se ainda não estiver instalado <br>
sudo dnf install epel-release # ou sudo yum install epel-release <br>

# Tente instalar o pacote desejado novamente <br>

**Outros**

[Remover Java](https://stackoverflow.com/questions/32565225/how-do-i-completly-remove-openjdk-from-redhat) <br>


**Network**

[Doc Network CentOS](https://docs.centos.org/en-US/centos/install-guide/NetworkSpoke-x86/) <br>

[How to Restart Network Service on CentOS 8 or RHEL 8](https://tecadmin.net/restart-network-service-on-centos8/) <br>
[TROUBLESHOOTING DE REDES: Resolvendo um problema REAL](https://www.youtube.com/watch?v=vPHPR86uobM) <br>
[10 Ferramentas indispensáveis para administrar sua rede local](https://www.linuxdescomplicado.com.br/2013/01/10-ferramentas-indispensaveis-para.html) <br>
[Monitorando interface de REDE com tcpdump](https://www.youtube.com/watch?v=fbQ50zst47w) <br>
[Como Verificar o Endereço de IP no Linux](https://pt.wikihow.com/Verificar-o-Endere%C3%A7o-de-IP-no-Linux) - [[TOP]] <br>
[How to Configure CentOS and Rocky Linux Network Settings](https://phoenixnap.com/kb/configure-centos-network-settings) - [[TOP]] <br>
[How Do I Find Out My Linux Gateway / Router IP Address?](https://www.cyberciti.biz/faq/how-to-find-gateway-ip-address/) - [[TOP]] <br>
[Formação em OpenVPN](https://github.com/Wanderson304/GSI-Gestao-da-Seguranca-da-Informacao/wiki/Servidor-de-VPN) <br>
[Como configurar as configurações de rede do CentOS e do Rocky Linux](https://phoenixnap.com/kb/configure-centos-network-settings) <br>
[Configuração de encaminhamento de pacote entre placas de redes](https://www.udemy.com/course/terminal-linux-do-zero-ao-gerenciamento-de-redes/learn/lecture/8475632#overview) - [[TOP]] <br>

[[Bbs:]] Sua ferramenta de gerencimento local de rede é o network-manager para qualquer distribuição linux <br>
Para instalar use o comando: [[apt  install network-manager]]

**Comandos**

Exibir todas as informações das interfaces de rede
- ifconfig <br>
Obs: talvez placas no status Down não sejam exibidas

Exibir todas as informações das interfaces de redes
- nmcli

Exibir status das interfaces / Devices 
- nmcli -p dev 

Exibir informações d euma interface especiifica
- ip a show mome_da_interface

Pesquisar se uma porta está sendo usada: <br>
- netstat -an | grep [[ [numero da porta] ]]  <br>

Retornar os IPs, serviços e usuarios conectados que estão usando a porta <br>
Ótimo para validar quem está usando a porta <br>
- lsof -i -P -n | grep LISTEN <br>

Exibir IP da placa de rede - resumido: <br>
[[Retorna os IPs das placas de rede]]
- ip -c -br a <br>

Exibir IP da placa de rede - com detalhes (colorido): <br>
[[Retorna os IPs das placas de rede e outras informações]]
- ip -c a<br>

Testar uma porta especifica <br>
- nc -l porta <br>

Exibir tabela de rotas e interfaces associadas <br>
- ip route show <br>

Exibir tabela de rotas e Gatway  <br>
- route -n <br>

Configurar rede de forma gráfica <br>
- nmtui <br>

Exibir qual processo está usando x porta <br>
- lsof -i :numero_porta

# Listar todas as portas TCP e UDP escutando (listening) <br>
ss -tuln <br>
# ou <br>
netstat -tuln <br>

# Verificar quais processos usam portas (lsof, para TCP e UDP) <br>
sudo lsof -i -P -n <br>

# Verificar qual processo está usando a porta SSH (22) <br>
sudo lsof -i :22 <br>
# ou <br>
sudo fuser 22/tcp <br>

# Listar apenas conexões TCP ativas e escutando <br>
netstat -tlnp <br>
# ou <br>
ss -tlp <br>

Informação de uma porta especifica <br>
ss -tulnp | grep :<porta> <br>

**Erros** <br>

[Bash: ifconfig: command not found](https://sempreupdate.com.br/ifconfig-command-not-found-como-corrigir-debian-ubuntu-linux-mint/) <br>
[Bash: IP: command not found](https://stackoverflow.com/questions/42679270/docker-bash-ip-command-not-found) <br>

**Outros**

[nmcli](https://people.freedesktop.org/~lkundrak/nm-docs/index.html) - Ferramenta de gerenciamento de redes - Parte 1<br>
[nmcli](https://people.freedesktop.org/~lkundrak/nm-docs/index.html) - Ferramenta de gerenciamento de redes - Parte 2<br>
[8 Netcat (nc) Command with Examples](https://www.tecmint.com/netcat-nc-command-examples/?fbclid=IwAR3kdAZGosO7LhYy_8CeZAGPttx0kJAzY1Z843KuFNEDHSPiYv9Ce96a2b8) - Utilitário para validação de porta e trafego de rede <br>
[Como faço para descobrir o endereço IP do meu gateway/roteador Linux?](https://www.cyberciti.biz/faq/how-to-find-gateway-ip-address/) <br>
[Netcat](https://www.certificacaolinux.com.br/comando-linux-netcat/) - Ferramenta de rede/trobleshooting e trafego <br>
[Netstat](https://www.certificacaolinux.com.br/comando-linux-netstat/) - Estatísticas de rede <br>
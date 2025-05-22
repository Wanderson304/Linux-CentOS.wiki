**Acesso Remoto**

Associado a [GSI Gestao  da Seguranca da Informacao/SSH](https://github.com/Wanderson304/GSI-Gestao-da-Seguranca-da-Informacao/wiki/SSH) <br>

1 - [Curso GNU Linux - Aula 27 - Processos](https://www.youtube.com/watch?v=tYpd8y-6N-U&list=PLuf64C8sPVT9L452PqdyYCNslctvCMs_n&index=27) <br>
2 - [Curso GNU Linux - Aula 28 - Processos](https://www.youtube.com/watch?v=j11Gb0S41JA&list=PLuf64C8sPVT9L452PqdyYCNslctvCMs_n&index=28) <br>
3 - [Curso GNU Linux - Aula 29 - Processos](https://www.youtube.com/watch?v=fFL315uCMIE&list=PLuf64C8sPVT9L452PqdyYCNslctvCMs_n&index=29) <br>
4 - [Curso GNU Linux - Aula 30 - Processos](https://www.youtube.com/watch?v=Ypv5ahAIhBg&list=PLuf64C8sPVT9L452PqdyYCNslctvCMs_n&index=30) <br>

**Outros**

[ssh.com](https://www.ssh.com/) <br>
[Como acessar SSH pelo CMD e PowerShell do Windows](https://duzeru.org/pt/blog/como-acessar-ssh-pelo-cmd-e-powershell-do-windows) <br>

[Como configurar as chaves SSH](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-ubuntu-20-04-pt) - [[TOP]] <br>
[Gerando e usando chaves SSH para autenticação de host remoto](https://cloud.ibm.com/docs/ssh-keys?topic=ssh-keys-generating-and-using-ssh-keys-for-remote-host-authentication&locale=pt-BR) <br>

[A conexão do servidor OpenSSH cai após alguns minutos de inatividade](https://www.cyberciti.biz/tips/open-ssh-server-connection-drops-out-after-few-or-n-minutes-of-inactivity.html) - [[TOP]] <br>
[How do I restart sshd daemon on Linux or Unix?](https://www.cyberciti.biz/faq/how-do-i-restart-sshd-daemon-on-linux-or-unix/) <br>
[How to Connect to a CentOS 7 Server via Remote Desktop Connection using xRDP](https://draculaservers.com/tutorials/install-xrdp-centos/) <br>
[How to Remote Desktop from windows to Centos server](https://www.youtube.com/watch?v=czDl0T1IA5w) <br>
[Error WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED](https://www.digitalocean.com/community/questions/warning-remote-host-identification-has-changed)- [[Solução]] <br>
[Error WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED](https://stackoverflow.com/questions/69146757/sshing-to-raspberry-pi-returns-middle-man-attack) - [[Solução II]]<br>

**Permissão de chave ssh para Windows vi cmd**

[**Source:**]( https://stackoverflow.com/a/43317244)  <br>
$path = ".\keyParsr3.pem" <br>
 - Reset to remove explict permissions <br>
icacls.exe $path /reset <br>
 - Give current user explicit read-permission <br>
icacls.exe $path /GRANT:R "$($env:USERNAME):(R)" <br>
- Disable inheritance and remove inherited permissions <br>
icacls.exe $path /inheritance:r <br>

Debugar tentativa de ssh:
- ssh -vvv user@seu_ip - [[Esse comando mostra varios erros]] 

Logs de erros de sessão:
- nano /var/log/secure

**Geração de chave SSH**

[Como configurar as chaves SSH no CentOS](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-centos7-pt) <br>
[How to set up SSH keys: Effective key management for secure remote connections](https://www.hostinger.com/tutorials/ssh/how-to-set-up-ssh-keys?utm_campaign=Generic-Tutorials-DSA|NT:Se|LO:BR-EN&utm_medium=ppc&gad_source=1&gclid=Cj0KCQjw16O_BhDNARIsAC3i2GDY_7M58gv-KniVuAhJe7IgGr-qhCptXwd5Nh4uzxY_z8cydgfv-BcaAjdsEALw_wcB) <br>
[Viewing SSH Public Key Using the ‘cat’ Command](https://www.webhosting.uk.com/kb/how-to-view-your-ssh-public-key-on-linux/) <br>

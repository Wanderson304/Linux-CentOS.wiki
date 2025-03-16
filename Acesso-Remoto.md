**Acesso Remoto**


**Treinamentos**

1 - [Curso GNU Linux - Aula 27 - Processos](https://www.youtube.com/watch?v=tYpd8y-6N-U&list=PLuf64C8sPVT9L452PqdyYCNslctvCMs_n&index=27) <br>
2 - [Curso GNU Linux - Aula 28 - Processos](https://www.youtube.com/watch?v=j11Gb0S41JA&list=PLuf64C8sPVT9L452PqdyYCNslctvCMs_n&index=28) <br>
3 - [Curso GNU Linux - Aula 29 - Processos](https://www.youtube.com/watch?v=fFL315uCMIE&list=PLuf64C8sPVT9L452PqdyYCNslctvCMs_n&index=29) <br>
4 - [Curso GNU Linux - Aula 30 - Processos](https://www.youtube.com/watch?v=Ypv5ahAIhBg&list=PLuf64C8sPVT9L452PqdyYCNslctvCMs_n&index=30) <br>

**Outros**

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

Logs de erros d esessão:
- nano /var/log/secure
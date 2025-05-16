**Vim**


[Comandos básicos de VI](https://canaltech.com.br/linux/conheca-e-aprenda-a-usar-o-editor-vim-no-linux/) <br>

- Abrir um arquivo <br>
  -- vim [nome do arquivo] <br>

- Iniciar modo inserção <br>
  -- Aperte insert ou **i** <br>

- Voltar para o modo de comandos <br>
  -- Aperte a tecla **Esc**. <br>

- Copiar uma linha <br>.
  -- Pressione v para entrar no modo exibição <br>
  -- Posicione o cursor na primeira letra da linha <br>
  -- Use as setas para esquerda para selecinar o texto desejado <br>
  -- Em seguida aperte **yy** para cópia<br>

- Copiar mais de uma linha <br>
  -- Pressione v para entrar no modo exibição <br>
  -- Posicione o cursor na primeira letra da linha <br>
  -- Use as setas para baixo ou para cima para selecionar o texto desejado <br>
  -- Em seguida aperte **yy** cópiar<br>

- Colar uma ou mais linha <br>
  -- Aperte **P** após copiar um conteúdo <br>

- Desfazer ultima ação. <br>
  -- o <br>

- Sair e salvar <br>
  -- :w Gravar o arquivo <br>
  -- :w! Forçar a Gravação do arquivo <br>
  -- :q! Sair sem salvar <br>
  -- :wq Sair e salvar <br>
  -- :wq! Forçar a Gravação do arquivo e sair <br>
  -- :x Forçar a Gravação do arquivo e sair <br>

- Deletar texto
  -- Pressione v para entrar no modo exibição <br>
  -- use as setas para selecionar o texto desejado <br>
  -- aperte **d** para deletar o texto selecionado <br>

- Comandos localização, visualização e posicionamento <br>
  -- Shift + G Desloca o cursor para última linha do texto<br>
  -- :[número] Desloca o cursor para a posição da linha especificada. <br>
      Exe: Linha linha 3 do texto :3.

  -- Executar comandos do terminal dentro do vim (Sem salvar a saída no arquivo atual)<br>
     Aperte **:[comando]** em seguida digite o comando desejado <br>
     Pode ser usado para abrir algum diretório de certificar-se se certo <br>
     documento está lá <br>

  -- Executar comandos do terminal dentro do vim (E salvar a saída no arquivo atual)<br>
     Aperte **: .! [comando]** a saída será salva no arquivo atual. <br>

  -- Exibir números de linhas no terminal <br>
     :set number <br>
  
  -- Remover o números de linhas no terminal <br>
     :set nonumber <br>


Obs: Crie um arquivo ulx1 (vim ulx1) <br>




**Vim**


[Comandos básicos de VI](https://canaltech.com.br/linux/conheca-e-aprenda-a-usar-o-editor-vim-no-linux/) <br>

- Abrir um arquivo <br>
  -- vim [nome do arquivo] <br>

- Iniciar modo inserção <br>
  -- Aperte insert ou **i** <br>

- Voltar para o modo de comandos <br>
  -- Aperte a tecla **Esc**. <br>

- Copiar uma linha <br>.
  -- Posicione o cursor na primeira letra da linha <br>
  -- Que deseja cópiar em seguida aperte **yy** <br>

- Copiar mais de uma linha <br>
  -- Posicione o cursor na primeira letra da primeira linha<br>
  -- Aperte o número de linha que deseja copiar a partir da primeira selecionada <br>
  -- Aperte **yy** <br>

- Desfazer ultima ação. <br>
  -- o <br>
  
- Colar uma ou mais linha <br>
  -- Aperte **P** após copiar um conteúdo <br>

- Sair e salvar <br>
  -- :w Gravar o arquivo <br>
  -- :w! Forçar a Gravação do arquivo <br>
  -- :q! Sair sem salvar <br>
  -- :wq Sair e salvar <br>
  -- :wq! Forçar a Gravação do arquivo e sair <br>
  -- :x Forçar a Gravação do arquivo e sair <br>

- Comandos localiação, visualização e posicionamento <br>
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




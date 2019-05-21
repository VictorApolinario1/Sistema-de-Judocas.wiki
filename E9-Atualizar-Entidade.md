Caso de Uso | E9 - Atualizar Entidade
--------- | ------
Descrição   | Atualiza os dados de uma Entidade previamente cadastrada no sistema.
Ator(es)    | Primário: Secretário
Prioridade    | Alta
Risco  | Baixo
Pre-condições / Suposições    | 1. O Secretário está com o sistema iniciado na tela principal.
Trigger    | Mudanças nos dados da Entidade são notificados ao Secretário.
Fluxo de Eventos  | 1. O Secretário seleciona a opção “Atualizar Entidade” no sistema; <br> 2. O Sistema exibe a tela de atualização de entidades; <br>3.	O Secretário fornece ao sistema o número de registro da Entidade a ser atualizada; <br>4. O Sistema exibe os dados da Entidade a ser atualizada <br>5. O Secretário fornece os novos dados da Entidade; <br> 6. O Secretário seleciona a opção “Atualizar Dados”; <br>7. O Sistema confirma a atualização dos dados da Entidade.
Fluxo Alternativo | 3.a. O Secretário não sabe o número de registro da Entidade <br>O Secretário seleciona a opção “Procurar Entidade”<br>O Sistema mostra a tela de busca de entidades;<br>O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade;<br>O Secretário seleciona a opção “Buscar”; <br>De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis entidades que o Secretário estava procurando; <br>O Secretário seleciona a Entidade que está procurando. 6.a Dados inválidos foram fornecidos<br>6.a.1	O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrijidos; <br>6.a.2	Retorna para o passo 3. <br>6.b	Dados obrigatórios não foram fornecidos<br>6.b.1	O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos; <br>6.b.2	Retorna para o passo 3. <br>
Pós-condições    | 
Requisitos não- funcionais relacionados     | E1-1. Usabilidade <br>E1-2. Integridade de Dados

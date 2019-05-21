Caso de Uso | E7 - Adicionar Entidade
--------- | ------
Descrição   | Registra uma Entidade no sistema
Ator(es)    | Primário: Secretário
Prioridade    | Alta
Risco  | Baixo
Pre-condições / Suposições    | 1. O secretário está com o sistema iniciado na tela principal.
Trigger    | Uma nova entidade oferecer prática de Judô;
Fluxo de Eventos    |1. O Professor informa que ministra aulas em uma entidade que ainda não está cadastrada no sistema e fornece-lhe os dados sobre a Entidade;<br> 2. O Secretário seleciona a opção “Cadastrar Entidade” no sistema; <br> 3. O Sistema exibe a tela de cadastro de entidades; <br> 4. O Secretário insere os dados da Entidade no Sistema; <br> 5. O Secretário seleciona a opção “Confirmar Cadastro”; <br>6. O Sistema confirma o cadastro da Entidade.
Fluxo Alternativo  | 5.a Dados inválidos foram fornecidos <br> 5.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrijidos; <br> 5.a.2 Retorna para o passo 3. <br> 5.b Dados obrigatórios não foram fornecidos <br> 5.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos; <br> 5.b.2 Retorna para o passo 3.
Pós-condições    |  
Requisitos não- funcionais relacionados     | E1-1. Usabilidade<br>E1-2. Confiabilidade


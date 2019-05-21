Caso de Uso | E4 - Adicionar Professor 
--------- | ------
Descrição   | Registra um professor no sistema
Ator(es)    | Primário: Secretário<br> Secundário: Professor
Prioridade    | Alta
Risco  | Baixo
Pre-condições / Suposições    | 1.	O secretário está com o sistema iniciado na tela principal.<br>2.	O Professor foi autorizado pela Federação para ministar aulas de judô;
Trigger    |O Professor solicita ao secretário sua filiação;
Fluxo de Eventos    | 1.	O Professor solicita seu cadastro;<br>2.	O Secretário seleciona a opção “Cadastrar Professor” no sistema;<br>3.	O Sistema exibe a tela de cadastro de professores;<br>4.	Se o Professor já tem registro no Sistema como Aluno<br>4.1	O Secretário seleciona a opção “Buscar Filiado”;<br>4.2	O Sistema mostra a tela de busca de filiados;<br>4.3	O Secretário informa os dados que sabe sobre o Professor;<br>4.4	O Secretário seleciona a opção “Buscar”<br>4.5	O Sistema mostra uma lista de possíveis Professores;<br>4.6	O Secretário seleciona o professor que está procurando;<br>5.	Senão<br>5.1	O Secretário insere os dados do Professor ao Sistema;<br>6.	O Secretário insere as Entidades em que o professor ministra aulas;<br>7.	O Secretário seleciona a opção “Confirmar Cadastro”;<br>8.	O Sistema confirma o cadastro do Professor e informa o número de filiado do mesmo;
Fluxo Alternativo  | 4.4.a	O Sistema não encontra nenhum Professor<br>4.4.a.1	O Sistema informa que não encontrou nenhum resultado para aquela busca;<br>4.4.a.1 Retorna para o passo 4.2<br>7.a	Dados inválidos foram fornecidos<br>7.a.1	O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrijidos;<br>7.a.2	Retorna para o passo 3.<br>7.b	Dados obrigatórios não foram fornecidos<br>7.b.1	O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos;<br>7.b.2	Retorna para o passo 3.
Pós-condições    | 
Requisitos não- funcionais relacionados     | E1-1. Usabilidade<br> E1-2. Confiabilidade
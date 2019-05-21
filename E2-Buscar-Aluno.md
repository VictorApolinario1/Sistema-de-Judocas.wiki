Caso de Uso | E2 - Buscar Aluno
--------- | ------
Descrição   | Pesquisa por alunos cadastrados no sistema
Ator(es)    | Primário: Secretário
Prioridade    | Alta
Risco  | Baixo
Pre-condições / Suposições    | 1.	Já existem alunos cadastrados no sistema;<br>2.	O secretário já sabe qual aluno vai buscar e algumas dados sobre ele;<br>3. O secretário está com o sistema iniciado na tela principal.
Trigger    | O Secretário necessecita dos dados de um aluno; Atualização de aluno;
Fluxo de Eventos    | 1. O Secretário seleciona a opção “Pesquisar Aluno” no sistema; <br> 2. O Sistema exibe a tela de busca de alunos;<br>3.	O Secretário fornece ao sistema os dados que ele já sabe sobre o aluno;<br>4.	O Secretário seleciona a opção “Buscar”;<br>5.	De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis alunos que o Secretário estava procurando.<br>
Fluxo Alternativo  | 4.a	O Sistema não encontrou nenhum Aluno com os dados informados<br>4.a.1	O Sistema informa que nenhum aluno foi encontrado com os dados fornecidos;<br>4.a.2	Retorna para o passo 2.
Pós-condições    | 
Requisitos não- funcionais relacionados     | E1-1. Performance

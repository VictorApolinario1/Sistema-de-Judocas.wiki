Caso de Uso | E5 - Buscar Professor
--------- | ------
Descrição   | Pesquisa por professores cadastrados no sistema
Ator(es)    | Primário: Secretário
Prioridade    | Alta
Risco  | Baixo
Pre-condições / Suposições    | 1. Já existem professores cadastrados no sistema;<br>2. O secretário já sabe qual professor vai buscar e algumas dados sobre ele;<br>3. O secretário está com o sistema iniciado na tela principal.
Trigger    | O Secretário necessecita dos dados de um professor; Atualização de professor
Fluxo de Eventos    | 1. O Secretário seleciona a opção “Pesquisar Professor” no sistema;<br>2. O Sistema exibe a tela de busca de professores;<br>3. O Secretário fornece ao sistema os dados que ele já sabe sobre o professor;<br>4. O Secretário seleciona a opção “Buscar”;<br>5. De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis professores que o Secretário estava procurando.
Fluxo Alternativo  | 4.a O Sistema não encontrou nenhum Professor com os dados informados<br> 4.a.1 O Sistema informa que nenhum professor foi encontrado com os dados fornecidos;<br> 4.a.2 Retorna para o passo 2.
Pós-condições    |  
Requisitos não- funcionais relacionados     | E1-1. Performance

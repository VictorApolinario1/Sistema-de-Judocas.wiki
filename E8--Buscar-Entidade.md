Caso de Uso | E8 - Buscar Entidade
--------- | ------
Descrição   | Pesquisa por entidades cadastradas no sistema
Ator(es)    | Primário: Secretário
Prioridade    | Alta
Risco  | Baixo
Pre-condições / Suposições    |1.	Já existem entidades cadastradas no sistema;<br>2.	O secretário já sabe qual entidade vai buscar e algumas dados sobre ela;<br>3.	O secretário está com o sistema iniciado na tela principal.
Trigger    | O Secretário necessecita dos dados de um entidade; Atualização de entidade;
Fluxo de Eventos    | 1.	O Secretário seleciona a opção “Pesquisar Entidades” no sistema;<br>2.	O Sistema exibe a tela de busca de entidades;<br>3.	O Secretário fornece ao sistema os dados que ele já sabe sobre a entidade;<br>4.	O Secretário seleciona a opção “Buscar”;<br>5.	De acordo com os dados fornecidos pelo Secretário, o sistema retorna uma lista de possíveis entidadees que o Secretário estava procurando.
Fluxo Alternativo  |4.a	O Sistema não encontrou nenhuma Entidade com os dados informados<br>4.a.1	O Sistema informa que nenhuma Entidade foi encontrada com os dados fornecidos;<br>4.a.2	Retorna para o passo 2.
Pós-condições    | 
Requisitos não- funcionais relacionados     | E1-1. Performance

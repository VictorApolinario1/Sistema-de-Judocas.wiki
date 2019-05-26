# Tabela de Cenários
<table>
<tr>
<th>Número</th>
<th>Cenário</th>
</tr>
<tr>
<td>01</td>
<td>FP</td>
</tr>
<tr>
<td>02</td>
<td>FP+FA01+FP</td>
</tr><tr>
<td>03</td>
<td>FP+FA02+FP</td>
</tr><tr>
<td>04</td>
<td>FP+FA03+FP</td>
</tr>
</table>

## Tabela de decisão
<table>
<tr>
<th></th>
<th></th>
<th>01</th>
<th>02</th>
<th>03</th>
<th>04</th>
</tr>
<tr>
<td>Decisão</td>
<td>Secretário sabe o número de registro de aluno?<br>
Dados inválidos foram fornecidos?<br>
Dados obrigatórios foram todos fornecidos?</td>
<td> Sim <br> - <br> - </td>
<td> Não <br> - <br> - </td>
<td> Sim <br> Sim <br> - </td>
<td> Sim <br> Sim <br> Sim </td>
</tr>
<tr>
<td>Ação</td>
<td>Seleciona opção buscar?<br>
Corrige dados?<br>
Fornece mais dados?</td>
<td> Não <br> - <br> - </td>
<td> Sim <br> - <br> - </td>
<td> Não <br> Sim <br> - </td>
<td> Sim <br> Sim <br> Sim </td>
</tr><tr>
</table>

# Especificação
## TC01
### Ambiente
* Cadastrar um professor novo no sistema
### Procedimento
* Selecionar opção "cadastrar professor"
* Inserir dados professor
* Selecione o botão confirmar.


### Valores
<table>
<tr>
<th></th>
<th>Nome</th>
<th>CBJ</th>
<th>CPF</th>
<th>E-mail</th>
<th>Data-nascimento</th>
<th>RG</th>
<th>Orgão</th>
<th>Fone 1</th>
<th>Fone2</th>
</tr>
<tr>
<td>TC01</td>
<td>Calebe</td>
<td>123</td>
<td>532.876.567-86</td>
<td>calebeteste@gmail.com</td>
<td>08/05/90</td>
<td>64.671.254-3</td>
<td>SSP</td>
<td>2222-4444</td>
<td></td>
</tr>
</table>

### Resultados
<table>
<tr>
<th></th>
<th>Nome do professor</th>
<th>Mensagem do sistema</th>
</tr>
<tr>
<td>TC01</td>
<td>Calebe</td>
<td>Confirma atualização de dados</td>
</tr>
</table>

## TC02
### Ambiente
* Professor possui cadastro como aluno
* Nome do professor ser "Marcos" e o número de registro ser "123"
* O secretário não sabe o número de registro do aluno
### Procedimento
* Selecionar opção "Cadastrar professor"
* Ache a opção "Buscar filiado"
* Seleciona "buscar"


### Valores
<table>
<tr>
<th></th>
<th>Nome</th>
<th>CBJ</th>
</tr>
<tr>
<td>TC01</td>
<td>Marcos</td>
<td>123</td>
</table>

### Resultados
<table>
<tr>
<th></th>
<th>Ação do sistema</th>
</tr>
<tr>
<td>TC01</td>
<td>Retorna que não encontrou nenhum professor</td>
</tr>
</table>

## TC03
### Ambiente
* Professor não ser cadastrado
* Ter entidade já cadastrada
### Procedimento
* Selecionar opção "cadastrar professor"
* Insere dados do professor
* Insere entidade
* Confirmar cadastro
* Insere correção dados professor
* Insere entidade
* Seleciona a opção "confirmar cadastro"

### Valores
<table>
<tr>
<th></th>
<th>Nome</th>
<th>CBJ</th>

</tr>
<tr>
<td>TC01</td>
<td>Marcos</td>
<td>123</td>
<td></td>
<td>Marcuide</td></tr>
<tr>

</table>

### Resultados
<table>
<tr>
<th></th>
<th>Nome do aluno</th>
<th>Mensagem do sistema</th>
</tr>
<tr>
<td>TC01</td>
<td>Marcuide</td>
<td>Dados invalidos fornecidos</td>
</tr>
<tr>
</tr>
<tr>
<td>TC02</td>
<td>Marcuide</td>
<td>Informa que dados inválidos foram fornecidos</td>
</tr>
</table>

## TC04
### Ambiente
* Professor já estar cadastrado
* Número de registro do professor ser 1243
### Procedimento
* Selecionar opção "adicionar professor"
* Fornece número de registro de professor
* Fornece novos dados do professor
* Seleciona a opção "atualizar dados"
* Fornece número de registro do professor
* Fornece novos dados que faltaram
* Seleciona a opção "atualizar dados"

### Valores
<table>
<tr>
<th></th>
<th>Nome</th>
<th>CBJ</th>
<th>CBJ digitado</th>
<th>Nome novo</th>
</tr>
<tr>
<td>TC01</td>
<td>Morcas</td>
<td>123</td>
<td></td>
<td>Marcuide</td></tr>
<tr>
<td>TC02</td>
<td>Morcas</td>
<td>123</td>
<td></td>
<td>Marcuide</td></tr>
</tr>
</table>

### Resultados
<table>
<tr>
<th></th>
<th>Nome do aluno</th>
<th>Mensagem do sistema</th>
</tr>
<tr>
<td>TC01</td>
<td>Dados obrigatorios não fornecidos</td>
<td></td>
</tr>
<tr>
</tr>

</table>
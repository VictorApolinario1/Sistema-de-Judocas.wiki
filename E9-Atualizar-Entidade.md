# Tabela de Cenários
<table>
<tr>
<th>Número </th>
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
<td>Secretário sabe o número de registro de Entidade?<br>
Dados inválidos foram fornecidos?<br>
Dados obrigatórios foram todos fornecidos?</td>
<td> Sim <br> - <br> - </td>
<td> Não <br> - <br> - </td>
<td> Sim <br> Sim <br> - </td>
<td> Sim <br> Não <br> Sim </td>
</tr>
<tr>
<td>Ação</td>
<td>Seleciona opção buscar?<br>
Corrige dados?<br>
Fornece mais dados?</td>
<td> Não <br> - <br> - </td>
<td> Sim <br> - <br> - </td>
<td> Não <br> Sim <br> - </td>
<td> Não <br> Não <br> Sim </td>
</tr><tr>
</table>

# Especificação
## TC01
### Ambiente
* Entidade já estar cadastrado
* Nome do Entidade ser "Fatec" ,ser do bairro Ipiranga número 139 e tel: 44477383
### Procedimento
* Selecionar opção "atualizar Entidade"
* Fornecer número CBJ do Entidade
* Fornecer novos dados
* Selecionar a opção "atualizar dados"

### Valores
<table>
<tr>
<th></th>
<th>Nome</th>
<th>Endereco</th>
<th>Tel</th>
<th>Bairro</th>
<th>Numero</th>
</tr>
<tr>
<td>TC01</td>
<td>Fatec</td>
<td>rua ipiranga</td>
<td>44477383</td>
<td>Ipiranga</td>
<td>139</td>
</tr>
</table>

### Resultados
<table>
<tr>
<th></th>
<th>Nome do Entidade</th>
<th>Mensagem do sistema</th>
</tr>
<tr>
<td>TC01</td>
<td>Fatec</td>
<td>Confirma atualização de dados</td>
</tr>
</table>

## TC02
### Ambiente
* Entidade já estar cadastrado
* Nome do Entidade ser "Mackenzie" e o número de registro ser "123",localizado na Maria Antonia
* O secretário não sabe o número de registro do Entidade
### Procedimento
* Selecionar opção "atualizar entidade"
* Fornece número de registro 
* Selecionar opção "procurar Entidade"
* Fornece dados
* Seleciona "buscar"
* Seleciona Entidade buscado

### Valores
<table>
<th>Nome</th>
<th>Endereco</th>
<th>Tel</th>
<th>Bairro</th>
<th>Numero</th>
</tr>
<tr>
<td>TC01</td>
<td>Mackenzie</td>
<td>rua Maria Antonia</td>
<td>44477383</td>
<td>Higienopolis</td>
<td>227</td>
</tr>
</table>

### Resultados
<table>
<tr>
<th></th>
<th>Ação do sistema</th>
</tr>
<tr>
<td>TC01</td>
<td>Retorna a lista de possíveis Entidades</td>
</tr>
</table>

## TC03
### Ambiente
* Entidade já estar cadastrado
* Número de registro do Entidade ser 123 porém digitou 1234 e outro digitou 123
### Procedimento
* Selecionar opção "atualizar Entidade"
* Fornece número de registro de Entidade
* Fornece novos dados do Entidade
* Seleciona a opção "atualizar dados"
* Fornece número de registro do Entidade
* Fornece novos dados corrigidos do Entidade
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
<td>Mackenzie</td>
<td>123</td>
<td>123</td>
<td>Harward</td></tr>
<tr>
<td>TC01</td>
<td>Mackenzie</td>
<td>123</td>
<td>1234</td>
<td>Harward</td></tr>

</table>

### Resultados
<table>
<tr>
<th></th>
<th>Nome do Entidade</th>
<th>Mensagem do sistema</th>
</tr>
<tr>
<td>TC01</td>
<td>Harward</td>
<td>Confirma atualização dos dados</td>
</tr>
<tr>
</tr>
<tr>
<td>TC02</td>
<td>Mackenzie</td>
<td>Informa que dados inválidos foram fornecidos</td>
</tr>
</table>

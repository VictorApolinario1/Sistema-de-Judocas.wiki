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
* Cadastrar um entidade novo no sistema
### Procedimento
* Selecionar opção "cadastrar entidade"
* Inserir dados entidade
* Selecione o botão confirmar.


### Valores
<table>
<tr>
<th></th>
<th>Nome</th>
<th>CBJ</th>
<th>CPF</th>
<th>Telefone</th>
<th>Telefone2</th>
<th>Rua</th>
<th>Número</th>
<th>Bairro</th>
<th>Cidade</th>
</tr>
<tr>
<td>TC01</td>
<td>RioJudo</td>
<td>123</td>
<td>532.876.567-86</td>
<td>4444-8888</td>
<td>2874-3902</td>
<td>Rua Maria Antonia</td>
<td>32</td>
<td>Ipiranga</td>
<td>SP</td>
<td></td>
</tr>
</table>

### Resultados
<table>
<tr>
<th></th>
<th>Nome do entidade</th>
<th>Mensagem do sistema</th>
</tr>
<tr>
<td>TC01</td>
<td>RioJudo</td>
<td>Confirma inserção de dados</td>
</tr>
</table>

## TC02
### Ambiente
* Entidade com dados invalidos
### Procedimento
* Selecionar opção "Cadastrar entidade"
* Insere informação nos campos de cadastro
* Selecionar opção "confirmar cadastro"
* Esperar o sistema validar os dados nos campos
* Sistema Solicita correção de dados 
* Corrigir erros 
* Selecionar opção "confirmar cadastro"


### Valores
<table>
<tr>
<th></th>
<th>Nome</th>
<th>CBJ</th>
<th>CPF</th>
<th>Telefone</th>
<th>Telefone2</th>
<th>Rua</th>
<th>Número</th>
<th>Bairro</th>
<th>Cidade</th>
</tr>
<tr>
<td>TC01</td>
<td>44</td>
<td>123</td>
<td>ooo6.567-86</td>
<td>4444-8888</td>
<td>2874-3902</td>
<td>Rua Maria Antonia</td>
<td>32</td>
<td>Ipiranga</td>
<td>SP</td>
<td></td>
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
<td>Retorna que dados estão invalidos</td>
</tr>
</table>

## TC03
### Ambiente
* Entidade não cadastrada
### Procedimento
* Selecionar opção "cadastrar entidade"
* Insere dados da entidade
* Selecionar a opção "confirmar cadastro"
* Insere dados da entidade, inclusive dados obrigatórios
* Seleciona "confirmar cadastro"

### Valores
<table>
<tr>
<th></th>
<th>Nome</th>
<th>CBJ</th>
<th>CPF</th>
<th>Telefone</th>
<th>Telefone2</th>
<th>Rua</th>
<th>Número</th>
<th>Bairro</th>
<th>Cidade</th>
</tr>
<tr>
<td>TC01</td>
<td>Fighters</td>
<td>123</td>
<td>ooo6.567-86</td>
<td>4444-8888</td>
<td>2874-3902</td>
<td>Rua fregonesia</td>
<td>32</td>
<td>IMooca</td>
<td>SP</td>
<td></td>
</tr>
</table>


### Resultados
<table>
<tr>
<th></th>
<th>Nome do entidade</th>
<th>Mensagem do sistema</th>
</tr>
<tr>
<td>TC01</td>
<td>Fighter</td>
<td>Dados não fornecidos</td>
</tr>
<tr>

</table>


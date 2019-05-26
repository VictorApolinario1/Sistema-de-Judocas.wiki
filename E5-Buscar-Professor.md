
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
</tr>
</table>

## Tabela de decisão
<table>
<tr>
<th></th>
<th></th>
<th>01</th>
<th>02</th>
</tr>
<tr>
<td>Decisão</td>
<td>Fornecer dados ao sistema sobre o aluno?<br>
Encontrar aluno?</td>
<td> Sim <br> Sim</td>
<td> Sim <br> Não</td>
</tr>
<tr>
<td>Ação</td>
<td>Sistema retorna lista de aluno?<br>
Sistema informa que nenhum aluno foi encontrado?</td>
<td> Sim <br> - </td>
<td> Não <br> Sim </td>
</tr><tr>
</table>

# Especificação
## TC01
### Ambiente
* Professor já estar cadastrado
* Nome do aluno ser "Joao"
### Procedimento
* Seleciona a opção "Pesquisar Professor"
* Fornece dados do professor
* Insere informação
* Seleciona a opção "Buscar"
### Valores
<table>
<tr>
<th></th>
<th>Nome</th>
<th>CBJ</th>
</tr>
<tr>
<td>TC01</td>
<td>Joao</td>
<td>310</td>
</table>

### Resultados
<table>
<tr>
<th></th>
<th>Ação do sistema</th>
</tr>
<tr>
<td>TC01</td>
<td>Retorna professores</td>
</tr>
</table>

## TC02
### Ambiente
* Professor já estar cadastrado
* Nome do aluno ser "Paulera"
### Procedimento
* Preenche campo de busca
### Valores
<table>
<tr>
<th></th>
<th>Nome</th>
<th>CBJ</th>
</tr>
<tr>
<td>TC01</td>
<td>Paulera</td>
<td>300</td>
</table>

### Resultados
<table>
<tr>
<th></th>
<th>Ação do sistema</th>
</tr>
<tr>
<td>TC01</td>
<td>Nenhum professor encontrado de acordo com os dados</td>
</tr>
</table>

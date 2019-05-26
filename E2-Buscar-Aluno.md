![](https://github.com/VictorApolinario1/Sistema-de-Judocas/blob/master/documentos/IMGs/E2.jpeg)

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
* Aluno já estar cadastrado
* Nome do aluno ser "Marcos"
### Procedimento
* Um ambiente não é necessário nesse caso
* Pegar informação de aluno
* Insere informação
* Selecionar opção "confirmar cadastro"
### Valores
<table>
<tr>
<th></th>
<th>Nome</th>
<th>CBJ</th>
</tr>
<tr>
<td>TC01</td>
<td>Victor</td>
<td>112</td>
</table>

### Resultados
<table>
<tr>
<th></th>
<th>Ação do sistema</th>
</tr>
<tr>
<td>TC01</td>
<td>Sistema confirma filiação</td>
</tr>
</table>

## TC02
### Ambiente
* Aluno já estar cadastrado
* Nome do aluno ser "Marcos"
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
<td>Marcos</td>
<td>112</td>
</table>

### Resultados
<table>
<tr>
<th></th>
<th>Ação do sistema</th>
</tr>
<tr>
<td>TC01</td>
<td>Sistema confirma filiação</td>
</tr>
</table>

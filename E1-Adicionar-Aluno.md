![](https://github.com/VictorApolinario1/Sistema-de-Judocas/blob/master/documentos/IMGs/E1.jpeg)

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
<th>03</th>
</tr>
<tr>
<td>Decisão</td>
<td>Preecheu todos os dados?<br>
Preencheu com dados inválidos<br>
Identificou campo obrigatório vazio?</td>
<td> Sim <br> - <br> - </td>
<td> Sim <br> Sim <br> - </td>
<td> Não <br> Não <br> Sim </td>
</tr>
<tr>
<td>Ação</td>
<td>Confirmar cadastro?<br>
Corrigir dados?<br>
Preencher campos vazios?</td>
<td> Sim <br> - <br> - </td>
<td> Não <br> Sim <br> - </td>
<td> Não <br> Sim <br> Sim </td>
</tr><tr>
</table>

# Especificação
## TC01
### Ambiente
* Um ambiente não é necessário nesse caso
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
<td>Victor</td>
<td>112</td>
<td></td>
<td>juvenaspigas@gmail.com</td>
<td>22/05/99</td>
<td>53.270.971.8</td>
<td>SSP</td>
<td>(13)991252088</td>
<td></td>
</tr>
</table>

### Resultados
<table>
<tr>
<th></th>
<th>Mensagem do sistema</th>
</tr>
<tr>
<td>TC01</td>
<td>Sistema informa que dados obrigatórios não foram fornecidos</td>
</tr>
</table>
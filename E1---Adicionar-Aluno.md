<h1>Tabela de cenários</h1>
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
            </tr>
            <tr>
                <td>03</td>
                <td>FP+FA02+FP</td>
            </tr>
        </table>
        <h2>Tabela de decisão</h2>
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
                <td>Preecheu todos os dados?<br>Preencheu com dados inválidos<br>Identificou campo obrigatório vazio?</td>
                <td>Sim<br>-<br>-</td>
                <td>Sim<br>Sim<br>-</td>
                <td>Não<br>Não<br>Sim</td>
            </tr>
            <tr>
                <td>Ação</td>
                <td>Confirmar cadastro?<br>Corrigir dados?<br>Preencher campos vazios?</td>
                <td>Sim<br>-<br>-</td>
                <td>Não<br>Sim<br>-</td>
                <td>Não<br>Sim<br>Sim</td>
            </tr>
        </table>
        <h1>Especificação</h1>
        <h2>TC02</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Um ambiente não é necessário nesse caso</li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Um ambiente não é necessário nesse caso</li>
            <li>Pegar informação de aluno</li>
            <li>Insere informação</li>
            <li>Selecionar opção "confirmar cadastro"</li>
        </ol>
        <h3>Valores</h3>
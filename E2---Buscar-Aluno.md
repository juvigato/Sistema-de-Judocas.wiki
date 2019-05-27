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
        </table>
        <h2>Tabela de decisão</h2>
        <table>
            <tr>
                <th></th>
                <th></th>
                <th>01</th>
                <th>02</th>
            </tr>
            <tr>
                <td>Decisão</td>
                <td>Fornecer dados ao sistema sobre o aluno?<br>Encontrar aluno?</td>
                <td>Sim<br>Sim</td>
                <td>Sim<br>Não</td>
            </tr>
            <tr>
                <td>Ação</td>
                <td>Sistema retorna lista de aluno?<br>Sistema informa que nenhum aluno foi encontrado?</td>
                <td>Sim<br>-</td>
                <td>Não<br>Sim</td>
            </tr>
        </table>
        <h1>Especificação</h1>
        <h2>01</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Aluno já estar cadastrado</li>
            <li>Nome do aluno ser "Juliana" e seu registro CBJ deve ser 112</li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Preenche campo de busca</li>
        </ol>
        <h3>Valores</h3>
        <table>
            <tr>
                <th></th>
                <th>Nome</th>
                <th>CBJ</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>Juliana</td>
                <td>112</td>
        </table>
        <h3>Resultados</h3>
        <table>
            <tr>
                <th></th>
                <th>Ação do sistema</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>Retorna lista de alunos encontrados</td>
            </tr>
        </table>
        <h2>02</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Aluno já estar cadastrado</li>
            <li>Nome do aluno ser "Juliana" e seu registro CBJ deve ser 112</li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Preenche campo de busca</li>
        </ol>
        <h3>Valores</h3>
        <table>
            <tr>
                <th></th>
                <th>Nome</th>
                <th>CBJ</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>Jubs</td>
                <td>112</td>
            </tr>
        </table>
        <h3>Resultados</h3>
        <table>
            <tr>
                <th></th>
                <th>Ação do sistema</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>Sistema informa que nenhum aluno foi encontrado</td>
            </tr>
        </table>
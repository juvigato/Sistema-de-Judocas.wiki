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
        <h2>TC01</h2>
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
                <th>Fone 2</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>Juliana</td>
                <td>112</td>
                <td>422.866.567-87</td>
                <td>ju.v@h.com</td>
                <td>08/03/99</td>
                <td>44.567.867-6</td>
                <td>SSP</td>
                <td>(11)4442-5678</td>
                <td>96382-5632</td>
            </tr>
        </table>
        <h3>Resultados</h3>
        <table>
            <tr>
                <th></th>
                <th>Mensagem do sistema</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>Sistema confirma filiação</td>
            </tr>
        </table>
        <h2>TC02</h2>
        <h3>Ambiente</h3>
        <p>Não possui ambiente</p>
        <h3>Procedimento</h3>
        <ol>
            <li>Um ambiente não é necessário nesse caso</li>
            <li>Pegar informação de aluno</li>
            <li>Insere informação</li>
            <li>Selecionar opção "confirmar cadastro"</li>
            <li>Corrige erros</li>
            <li>Selecionar opção "confirmar cadastro"</li>
        </ol>
        <h3>Valores</h3>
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
                <th>Fone 2</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>Juliana</td>
                <td>112</td>
                <td>Rua Lacerda</td>
                <td>ju.v@h.com</td>
                <td>08/03/99</td>
                <td>44.567.867-6</td>
                <td>SSP</td>
                <td>(11)4442-5678</td>
                <td>96382-5632</td>
            </tr>
        </table>
        <h3>Resultados</h3>
        <table>
            <tr>
                <th></th>
                <th>Mensagem do sistema</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>Sistema informa que dados inválidos foram fornecidos</td>
            </tr>
        </table>
        <h2>TC03</h2>
        <h3>Ambiente</h3>
        <p>Não possui ambiente</p>
        <h3>Procedimento</h3>
        <ol>
            <li>Um ambiente não é necessário nesse caso</li>
            <li>Pegar informação de aluno</li>
            <li>Insere informação</li>
            <li>Selecionar opção "confirmar cadastro"</li>
            <li>Solicita dados obrigatórios</li>
            <li>Selecionar opção "confirmar cadastro"</li>
        </ol>
        <h3>Valores</h3>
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
                <th>Fone 2</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>Juliana</td>
                <td>112</td>
                <td></td>
                <td>ju.v@h.com</td>
                <td>08/03/99</td>
                <td>44.567.867-6</td>
                <td>SSP</td>
                <td>(11)4442-5678</td>
                <td>96382-5632</td>
            </tr>
        </table>
        <h3>Resultados</h3>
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
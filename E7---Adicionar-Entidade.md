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
                <td>Dados inválidos foram fornecidos?<br>Dados obrigatórios faltaram ser fornecidos?</td>
                <td>-<br>-</td>
                <td>Sim<br>-</td>
                <td>Não<br>Sim</td>
            </tr>
            <tr>
                <td>Ação</td>
                <td>Corrige dados?<br>Fornece dados obrigatórios que faltaram?</td>
                <td>-<br>-</td>
                <td>Sim<br>-</td>
                <td>Não<br>Sim</td>
            </tr>
        </table>
        <h1>Especificação</h1>
        <h2>TC01</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Entidade não estar cadastrada</li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Selecionar opção "cadastrar entidade"</li>
            <li>Insere dados da entidade</li>
            <li>Selecionar a opção "confirmar cadastro"</li>
        </ol>
        <h3>Valores</h3>
        <table>
            <tr>
                <th></th>
                <th>Nome</th>
                <th>CNPJ</th>
                <th>Fone 1</th>
                <th>Fone 2</th>
                <th>Endereço</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>June</td>
                <td>50.356.456/0001</td>
                <td>4427-6345</td>
                <td>4434-5346</td>
                <td>Rua Giancinto Tognato, 910, Centro, São Judas</td>
        </table>
        <h3>Resultados</h3>
        <table>
            <tr>
                <th></th>
                <th>Mensagem do sistema</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>Confirma cadastro da Entidade</td>
            </tr>
        </table>
        <h2>TC02</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Entidade não estar cadastrada</li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Selecionar opção "cadastrar entidade"</li>
            <li>Insere dados da entidade</li>
            <li>Selecionar a opção "confirmar cadastro"</li>
            <li>Insere dados corrigidos da entidade</li>
            <li>Seleciona a opção "confirma cadastro"</li>
        </ol>
        <h3>Valores</h3>
        <table>
            <tr>
                <th></th>
                <th>Nome</th>
                <th>CNPJ</th>
                <th>Fone 1</th>
                <th>Fone 2</th>
                <th>Endereço</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>June</td>
                <td>ok</td>
                <td>4427-6345</td>
                <td>4434-5346</td>
                <td>Rua Giancinto Tognato, 910, Centro, São Judas</td>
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
                <td>Informa que dados inválidos foram fornecidos</td>
            </tr>
        </table>
        <h2>TC03</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Entidade não estar cadastrada</li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Selecionar opção "cadastrar entidade"</li>
            <li>Insere dados da entidade</li>
            <li>Selecionar a opção "confirmar cadastro"</li>
            <li>Insere dados da entidade, inclusive dados obrigatórios</li>
            <li>Seleciona "confirmar cadastro"</li>
        </ol>
        <h3>Valores</h3>
        <table>
            <tr>
                <th></th>
                <th>Nome</th>
                <th>CNPJ</th>
                <th>Fone 1</th>
                <th>Fone 2</th>
                <th>Endereço</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>June</td>
                <td></td>
                <td>4427-6345</td>
                <td>4434-5346</td>
                <td>Rua Giancinto Tognato, 910, Centro, São Judas</td>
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
                <td>Informa que dados obrigatórios não foram fornecidos</td>
            </tr>
        </table>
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
                <td>O sistema encontra entidade?</td>
                <td>Sim</td>
                <td>Não</td>
            </tr>
            <tr>
                <td>Ação</td>
                <td>Fornece dados novamente?</td>
                <td>-</td>
                <td>Sim</td>
            </tr>
        </table>
        <h1>Especificação</h1>
        <h2>TC01</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Entidade estar cadastrada no sistema</li>
            <li>Nome ser June, CNPJ ser 50.356.456/0001, Fone 1 ser 4427-6345, fone 2 ser 4434-5346, endereço ser Rua Giancinto Tognato, 910, Centro, São Judas</td></li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Seleciona a opção "Pesquisar Entidade"</li>
            <li>Fornece dados da Entidade</li>
            <li>Seleciona a opção "Buscar"</li>
        </ol>
        <h3>Valores</h3>
        <table>
            <tr>
                <th></th>
                <th>Nome</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>June</td>
        </table>
        <h3>Resultados</h3>
        <table>
            <tr>
                <th></th>
                <th>Ação do sistema</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>Retorna lista de possíveis entidades</td>
            </tr>
        </table>
        <h2>TC02</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Entidade estar cadastrada no sistema</li>
            <li>Nome ser June, CNPJ ser 50.356.456/0001, Fone 1 ser 4427-6345, fone 2 ser 4434-5346, endereço ser Rua Giancinto Tognato, 910, Centro, São Judas</td></li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Seleciona a opção "Pesquisar Entidade"</li>
            <li>Fornece dados da Entidade</li>
            <li>Seleciona a opção "Buscar"</li>
            <li>Fornece dados da entidade novamente</li>
            <li>Seleciona a opção "Buscar"</li>
        </ol>
        <h3>Valores</h3>
        <table>
            <tr>
                <th></th>
                <th>Nome</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>Junee</td>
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
                <td>Informa que nenhuma entidade foi encontrada com os dados fornecidos</td>
            </tr>
        </table>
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
                <td>O sistema encontra professor??<br>Secretário fornece novamente os dados?</td>
                <td>Sim<br></td>
                <td>Não<br>Sim</td>
            </tr>
            <tr>
                <td>Ação</td>
                <td>Adiciona ou corrige dados fornecidos?</td>
                <td>-</td>
                <td>Sim</td>
            </tr>
        </table>
        <h1>Especificação</h1>
        <h2>TC01</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Professor estar cadastrado no sistema?</li>
            <li>Nome do professor ser "Jimin" e registro ser 1254</li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Seleciona a opção "Pesquisar Professor"</li>
            <li>Fornece dados do professor</li>
            <li>Seleciona a opção "Buscar"</li>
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
                <td>Jimin</td>
                <td>1254</td>
        </table>
        <h3>Resultados</h3>
        <table>
            <tr>
                <th></th>
                <th>Ação do sistema</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>Retorna lista de possíveis professores buscados</td>
            </tr>
        </table>
        <h2>TC02</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Professor estar cadastrado no sistema?</li>
            <li>Nome do professor ser "Jimin" e registro ser 1254</li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Seleciona a opção "Pesquisar Professor"</li>
            <li>Fornece dados do professor</li>
            <li>Seleciona a opção "Buscar"</li>
            <li>Fornece dados do professor novamente</li>
            <li>Seleciona a opção "Buscar"</li>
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
                <td>/Jimin</td>
                <td>1255</td>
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
                <td>Informa que nenhum professor foi encontrado com os dados fornecidos</td>
            </tr>
        </table>
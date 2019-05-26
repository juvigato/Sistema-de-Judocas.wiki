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
            <tr>
                <td>04</td>
                <td>FP+FA03+FP</td>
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
                <th>04</th>
            </tr>
            <tr>
                <td>Decisão</td>
                <td>Sabe o número de registro de entidade?<br>Dados inválidos foram fornecidos?<br>Faltaram ser fornecidos dados obrigatórios?</td>
                <td>Sim<br>-<br>-</td>
                <td>Não<br>-<br>-</td>
                <td>Sim<br>Sim<br>-</td>
                <td>Sim<br>Não<br>Sim</td>
            </tr>
            <tr>
                <td>Ação</td>
                <td>Seleciona opção de buscar?<br>Dados inválidos foram corrigidos?<br>Fornece dados que faltaram?</td>
                <td>-<br>-<br>-</td>
                <td>Sim<br>-<br>-</td>
                <td>Não<br>Sim<br>-</td>
                <td>Não<br>Não<br>Sim</td>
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
            <li>Seleciona opção "atualizar entidade"</li>
            <li>Fornecer número de registro de entidade</li>
            <li>Fornecer novos dados da entidade</li>
            <li>Selecionar a opção "atualizar dados"</li>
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
                <td>Junee</td>
                <td>50.356.456/0001</td>
                <td>4427-6345</td>
                <td>4434-5346</td>
                <td>Rua Giancinto Tognato, 910, Centro, São Judas</td>
            </tr>
        </table>
        <h3>Resultados</h3>
        <table>
            <tr>
                <th></th>
                <th>Nome</th>
                <th>Mensagem do sistema</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>Junee</td>
                <td>Confirma atualização de dados</td>
            </tr>
        </table>
        <h2>TC02</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Entidade estar cadastrada no sistema</li>
            <li>Nome ser June, CNPJ ser 50.356.456/0001, Fone 1 ser 4427-6345, fone 2 ser 4434-5346, endereço ser Rua Giancinto Tognato, 910, Centro, São Judas</td></li>
            <li>Secretário não sabe o número de registro da entidade</li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Selecionar opção "atualizar entidade"</li>
            <li>Fornece número de registro da entidade</li>
            <li>Seleciona "procurar entidade"</li>
            <li>Fornece dados da entidade</li>
            <li>Seleciona a opção "Busca"</li>
            <li>Seleciona Entidade procurada</li>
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
            </tr>
        </table>
        <h3>Resultados</h3>
        <table>
            <tr>
                <th></th>
                <th>Nome</th>
                <th>Ação do sistema</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>June</td>
                <td>Retorna lista de possíveis entidades</td>
            </tr>
        </table>
        <h2>TC03</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Entidade estar cadastrada no sistema</li>
            <li>Nome ser June, CNPJ ser 50.356.456/0001, Fone 1 ser 4427-6345, fone 2 ser 4434-5346, endereço ser Rua Giancinto Tognato, 910, Centro, São Judas</td></li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Seleciona opção "atualizar entidade"</li>
            <li>Fornecer número de registro de entidade</li>
            <li>Fornecer novos dados da entidade</li>
            <li>Selecionar a opção "atualizar dados"</li>
            <li>Fornece novos os novos dados da entidade de forma válida</li>
            <li>Seleciona "atualizar dados"</li>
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
                <td>Junee</td>
                <td>50.356.456/0001</td>
                <td>4427-6345</td>
                <td>4434-5346</td>
                <td>Rua Giancinto Tognato, 910, Centro, São Judas</td>
            </tr>
            <tr>
                <td>TC02</td>
                <td>Junee</td>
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
                <th>Nome</th>
                <th>Mensagem do sistema</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>Junee</td>
                <td>Confirma atualização dos dados da entidade</td>
            </tr>
            <tr>
                <td>TC02</td>
                <td>June</td>
                <td>Informa que dados inválidos foram fornecidos</td>
            </tr>
        </table>
        <h2>TC04</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Entidade estar cadastrada no sistema</li>
            <li>Nome ser June, CNPJ ser 50.356.456/0001, Fone 1 ser 4427-6345, fone 2 ser 4434-5346, endereço ser Rua Giancinto Tognato, 910, Centro, São Judas</td></li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Seleciona opção "atualizar entidade"</li>
            <li>Fornecer número de registro de entidade</li>
            <li>Fornecer novos dados da entidade</li>
            <li>Selecionar a opção "atualizar dados"</li>
            <li>Fornece número de registro da entidade</li>
            <li>Fornece novos dados da entidade, inclusive os obrigatórios</li>
            <li>Seleciona a opção "atualizar dados"</li>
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
                <td>Junee</td>
                <td>50.356.456/0001</td>
                <td>4427-6345</td>
                <td>4434-5346</td>
                <td>Rua Giancinto Tognato, 910, Centro, São Judas</td>
            </tr>
            <tr>
                <td>TC02</td>
                <td>Junee</td>
                <td>50.356.456/0001</td>
                <td>4427-6345</td>
                <td>4434-5346</td>
                <td>Rua Giancinto Tognato, 910, Centro, São Judas</td>
            </tr>
        </table>
        <h3>Resultados</h3>
        <table>
            <tr>
                <th></th>
                <th>Nome</th>
                <th>Mensagem do sistema</th>
            </tr>
            <tr>
                <td>TC02</td>
                <td>Junee</td>
                <td>Confirma atualização de dados</td>
            </tr>
            <tr>
                <td>TC02</td>
                <td>June</td>
                <td>Informa que dados obrigatórios não foram fornecidos</td>
            </tr>
        </table>
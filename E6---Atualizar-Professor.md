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
                <td>Secretário sabe o número de registro de professor?<br>Dados inválidos foram fornecidos?<br>Faltaram ser fornecidos dados obrigatórios?</td>
                <td>Sim<br>-<br>-</td>
                <td>Não<br>-<br>-</td>
                <td>Sim<br>Sim<br>-</td>
                <td>Sim<br>Não<br>Sim</td>
            </tr>
            <tr>
                <td>Ação</td>
                <td>Atualizar dados do professor?<br>Corrige dados inválidos?<br>Fornece dados que faltaram?</td>
                <td>Sim<br>-<br>-</td>
                <td>Não<br>-<br>-</td>
                <td>Sim<br>Sim<br>-</td>
                <td>Sim<br>Não<br>Sim</td>
            </tr>
        </table>
        <h1>Especificação</h1>
        <h2>01</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Professor estar cadastrado no sistema</li>
            <li>Informações do professor serem nome como jimin, registro 1254, data-nascimento 08/04/1999, telefone 1 ser 4428-6654, telefone 2 ser 98676-5465, CPF 854.645.667-84, RG 50.254.368-6, Endereço Rua Santo Antonio, 56, Centro, São Paulo.</li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Seleciona opção "atualizar professor"</li>
            <li>Fornecer número CBJ do professor</li>
            <li>Fornecer novos dados do professor</li>
            <li>Selecionar a opção "atualizar dados"</li>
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
                <td>Jaymin</td>
                <td>1254</td>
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
                <th>Nome do professor</th>
                <th>Mensagem do sistema</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>Jaymin</td>
                <td>Confirma atualização de dados</td>
            </tr>
        </table>
        <h2>02</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Professor estar cadastrado no sistema</li>
            <li>Secretário não sabe o número de registro do Professor</li>
            <li>Informações do professor serem nome como jimin, registro 1254, data-nascimento 08/04/1999, telefone 1 ser 4428-6654, telefone 2 ser 98676-5465, CPF 854.645.667-84, RG 50.254.368-6, Endereço Rua Santo Antonio, 56, Centro, São Paulo.</li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Selecionar opção "atualizar professor"</li>
            <li>Fornece número de registro do professor</li>
            <li>seleciona a opção "Procurar Professor"</li>
            <li>fornece dados sobre o professor</li>
            <li>seleciona a opção "buscar"</li>
            <li>Seleciona o professor buscado</li>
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
                <td>Jimin</td>
                <td>1254</td>
                <td>854.645.667-84</td>
                <td>jimin@gmail.com</td>
                <td>08/04/1999</td>
                <td>50.254.368-6</td>
                <td>SSP</td>
                <td>4428-6654</td>
                <td>98676-5465</td>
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
                <td>Retorna lista de possíveis professores</td>
            </tr>
        </table>
        <h2>03</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Professor estar cadastrado no sistema</li>
            <li>Informações do professor serem nome como jimin, registro 1254, data-nascimento 08/04/1999, telefone 1 ser 4428-6654, telefone 2 ser 98676-5465, CPF 854.645.667-84, RG 50.254.368-6, Endereço Rua Santo Antonio, 56, Centro, São Paulo.</li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Seleciona opção "atualizar professor"</li>
            <li>Fornecer número CBJ do professor</li>
            <li>Fornecer novos dados do professor</li>
            <li>Selecionar a opção "atualizar dados"</li>
            <li>Fornece número de registro do professor</li>
            <li>Fornece novos dados corrigidos do professor</li>
            <li>Seleciona a opção "atualizar dados"</li>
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
                <td>Jimin</td>
                <td>1255</td>
                <td>854.645.667-84</td>
                <td>jimin@gmail.com</td>
                <td>08/04/1999</td>
                <td>50.254.368-6</td>
                <td>SSP</td>
                <td>4428-6654</td>
                <td>98676-5465</td>
            </tr>
            <tr>
                <td>TC02</td>
                <td>Jimin</td>
                <td>Jay</td>
                <td>854.645.667-84</td>
                <td>jimin@gmail.com</td>
                <td>08/04/1999</td>
                <td>50.254.368-6</td>
                <td>SSP</td>
                <td>4428-6654</td>
                <td>98676-5465</td>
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
                <td>Confirma atualização de dados</td>
           </tr>
            <tr>
                <td>TC02</td>
                <td>Informa que dados inválidos foram fornecidos</td>
            </tr>
        </table>
        <h2>04</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Professor estar cadastrado no sistema</li>
            <li>Informações do professor serem nome como jimin, registro 1254, data-nascimento 08/04/1999, telefone 1 ser 4428-6654, telefone 2 ser 98676-5465, CPF 854.645.667-84, RG 50.254.368-6, Endereço Rua Santo Antonio, 56, Centro, São Paulo.</li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Seleciona opção "atualizar professor"</li>
            <li>Fornecer número CBJ do professor</li>
            <li>Fornecer novos dados do professor</li>
            <li>Selecionar a opção "atualizar dados"</li>
            <li>Fornece número de registro do professor</li>
            <li>Fornece novos dados do professor, inclusive os obrigatórios</li>
            <li>Seleciona a opção "atualizar dados"</li>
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
                <td>Jimin</td>
                <td>1255</td>
                <td>854.645.667-84</td>
                <td>jimin@gmail.com</td>
                <td>08/04/1999</td>
                <td>50.254.368-6</td>
                <td>SSP</td>
                <td>4428-6654</td>
                <td>98676-5465</td>
            </tr>
<tr>
                <td>TC02</td>
                <td>Jimin</td>
                <td> </td>
                <td>854.645.667-84</td>
                <td>jimin@gmail.com</td>
                <td>08/04/1999</td>
                <td>50.254.368-6</td>
                <td>SSP</td>
                <td>4428-6654</td>
                <td>98676-5465</td>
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
                <td>Confirma atualização de dados</td>
           </tr>
            <tr>
                <td>TC02</td>
                <td>Informa que dados obrigatórios não foram fornecidos</td>
            </tr>
        </table>
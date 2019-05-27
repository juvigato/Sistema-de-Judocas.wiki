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
                <td>Sistema encontra professor?<br>Dados inválidos foram fornecidos?<br>Dados obrigatórios faltaram ser fornecidos?</td>
                <td>Sim<br>-<br>-</td>
                <td>Não<br>-<br>-</td>
                <td>Sim<br>Sim<br>-</td>
                <td>Sim<br>Não<br>Sim</td>
            </tr>
            <tr>
                <td>Ação</td>
                <td>Buscar filiado?<br>Corrige dados?<br>Fornece dados obrigatórios que faltaram?</td>
                <td>Não<br>-<br>-</td>
                <td>Sim<br>-<br>-</td>
                <td>Sim<br>Sim<br>-</td>
                <td>Sim<br>Não<br>Sim</td>
            </tr>
        </table>
        <h1>Especificação</h1>
        <h2>01</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Professor não possui cadastro</li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Selecionar opção "cadastrar professor"</li>
            <li>Insere dados do professor</li>
            <li>Selecionar a opção "confirmar cadastro"</li>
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
                <td>501.866.567-67</td>
                <td>jimin@h.com</td>
                <td>19/07/95</td>
                <td>44.127.867-6</td>
                <td>SSP</td>
                <td>(11)4342-5678</td>
                <td>96942-5632</td>
        </table>
        <h3>Resultados</h3>
        <table>
            <tr>
                <th></th>
                <th>Mensagem do sistema</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>Confirma cadastro do professor</td>
            </tr>
        </table>
        <h2>02</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Professor possui cadastro como aluno</li>
            <li>Nome do professor ser "Jimin" e o número de registro ser "1254"</li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Seleciona opção "Cadastrar professor"</li>
            <li>Seleciona opção "Buscar Filiado"</li>
            <li>Seleciona "buscar"</li>
            <li>Seleciona "buscar"</li>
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
                <td>Jimina</td>
                <td>1254</td>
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
                <td>Informa que não encontrou nenhum resultado para aquela pesquisa</td>
            </tr>
        </table>
        <h2>03</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Professor não ser cadastrado</li>
            <li>Ter entidade já cadastrada</li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Selecionar opção "cadastrar professor"</li>
            <li>Insere dados do professor</li>
            <li>Insere entidade</li>
            <li>Seleciona "confirmar cadastro"</li>
            <li>Insere dados corrigidos do professor</li>
            <li>Insere entidade</li>
            <li>Seleciona "confirmar cadastro"</li>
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
                <td>Jay</td>
                <td>501.866.567-67</td>
                <td>jimin@h.com</td>
                <td>19/07/95</td>
                <td>44.127.867-6</td>
                <td>SSP</td>
                <td>(11)4342-5678</td>
                <td>96942-5632</td>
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
        <h2>04</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Professor não ser cadastrado</li>
            <li>Ter entidade já cadastrada</li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Selecionar opção "cadastra professor"</li>
            <li>Insere dados do professor</li>
            <li>Insere entidade</li>
            <li>Seleciona a opção "confirma cadastro"</li>
            <li>Insere dados obrigatórios</li>
            <li>Insere entidade</li>
            <li>Seleciona "confirmar cadastro"</li>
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
                <td>  </td>
                <td>jimin@h.com</td>
                <td>19/07/95</td>
                <td>44.127.867-6</td>
                <td>SSP</td>
                <td>(11)4342-5678</td>
                <td>96942-5632</td>
        </table>
        <h3>Resultados</h3>
        <table>
            <tr>
                <th></th>
                <th>Nome do aluno</th>
                <th>Mensagem do sistema</th>
            </tr>
            <tr>
                <td>TC01</td>
                <td>Informa que dados obrigatórios não foram fornecidos</td>
            </tr>
        </table>
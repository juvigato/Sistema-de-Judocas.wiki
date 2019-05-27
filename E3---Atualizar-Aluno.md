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
                <td>FP+FA01</td>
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
                <td>Secretário sabe o número de registro de aluno?<br>Dados inválidos foram fornecidos?<br>Dados obrigatórios foram todos fornecidos?</td>
                <td>Sim<br>-<br>-</td>
                <td>Não<br>-<br>-</td>
                <td>Sim<br>Sim<br>-</td>
                <td>Sim<br>Não<br>Sim</td>
            </tr>
            <tr>
                <td>Ação</td>
                <td>Seleciona opção buscar?<br>Corrige dados?<br>Fornece mais dados?</td>
                <td>Não<br>-<br>-</td>
                <td>Sim<br>-<br>-</td>
                <td>Não<br>Sim<br>-</td>
                <td>Não<br>Não<br>Sim</td>
            </tr>
        </table>
        <h1>Especificação</h1>
        <h2>01</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Aluno já estar cadastrado</li>
            <li>Nome do aluno ser "Leo" e o número de registro ser "1244", CPF 422.866.567-87, email ser leo@l.com, data-nascimento 08/04/99, RG 44.561.267-1, orgão SSP, telefone 1 ser 2342-5678, telefone 2 ser 96382-7732.</li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Selecionar opção "atualizar aluno"</li>
            <li>Fornecer nome do aluno</li>
            <li>Fornecer novos dados</li>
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
                <td>Leo</td>
                <td>1244</td>
                <td>422.866.567-87</td>
                <td>leo@l.com</td>
                <td>08/04/99</td>
                <td>44.561.267-1</td>
                <td>SSP</td>
                <td>2342-5678</td>
                <td>96382-7732</td>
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
                <td>Leona</td>
                <td>Confirma atualização de dados</td>
            </tr>
        </table>
        <h2>02</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Aluno já estar cadastrado</li>
            <li>Nome do aluno ser "Leo" e o número de registro ser "1244", CPF 422.866.567-87, email ser leo@l.com, data-nascimento 08/04/99, RG 44.561.267-1, orgão SSP, telefone 1 ser 2342-5678, telefone 2 ser 96382-7732.</li>
            <li>O secretário não sabe o número de registro do aluno</li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Selecionar opção "procurar aluno"</li>
            <li>Fornece dados</li>
            <li>Seleciona "buscar"</li>
            <li>Seleciona aluno buscado</li>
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
                <td>Leon</td>
                <td>1244</td>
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
                <td>Retorna lista de possíveis alunos</td>
            </tr>
        </table>
        <h2>03</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Aluno já estar cadastrado</li>
            <li>Nome do aluno ser "Leo" e o número de registro ser "1244", CPF 422.866.567-87, email ser leo@l.com, data-nascimento 08/04/99, RG 44.561.267-1, orgão SSP, telefone 1 ser 2342-5678, telefone 2 ser 96382-7732.</li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Selecionar opção "atualizar aluno"</li>
            <li>Fornece número de registro de aluno</li>
            <li>Fornece novos dados do aluno</li>
            <li>Seleciona a opção "atualizar dados"</li>
            <li>Fornece número de registro do aluno</li>
            <li>Fornece novos dados corrigidos do aluno</li>
            <li>Seleciona a opção "atualizar dados"</li>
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
                <td>Leon</td>
                <td>1243</td>
            </tr>
            <tr>
                <td>TC02</td>
                <td>Leon</td>
                <td>Laura</td>
            </tr>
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
                <td>Leona</td>
                <td>Confirma atualização dos dados</td>
            </tr>
            <tr>
                <td>TC02</td>
                <td>Leon</td>
                <td>Informa que dados inválidos foram fornecidos</td>
            </tr>
        </table>
        <h2>04</h2>
        <h3>Ambiente</h3>
        <ul>
            <li>Aluno já estar cadastrado</li>
            <li>Nome do aluno ser "Leo" e o número de registro ser "1244", CPF 422.866.567-87, email ser leo@l.com, data-nascimento 08/04/99, RG 44.561.267-1, orgão SSP, telefone 1 ser 2342-5678, telefone 2 ser 96382-7732</li>
        </ul>
        <h3>Procedimento</h3>
        <ol>
            <li>Selecionar opção "atualizar aluno"</li>
            <li>Fornece número de registro de aluno</li>
            <li>Fornece novos dados do aluno</li>
            <li>Seleciona a opção "atualizar dados"</li>
            <li>Fornece número de registro do aluno</li>
            <li>Fornece dados que faltaram</li>
            <li>Seleciona a opção "atualizar dados"</li>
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
                <td>Leona</td>
                <td>1244</td>
            </tr>
            <tr>
                <td>TC02</td>
                <td>Leona</td>
                <td></td>
            </tr>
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
                <td>Leona</td>
                <td>Confirma atualização dos dados</td>
            </tr>
            <tr>
                <td>TC02</td>
                <td>Leo</td>
                <td>Informa que dados obrigatórios não foram fornecidos</td>
            </tr>
        </table>
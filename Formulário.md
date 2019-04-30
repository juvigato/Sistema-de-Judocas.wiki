<table border="1">
    <tr>
        <td>Casos de Uso</td>
        <th>E1 - Adicionar Aluno</th>
    </tr>
    <tr>
        <td>Descrição</td>
        <td>Registra dados do aluno no sistema</td>
    </tr>
    <tr>
        <td>Ator(es)</td>
        <td>Primário: Secretário; <br/> Secundário: Aluno, Professor</td>
    </tr>
    <tr>
        <td>Prioridade</td>
        <td>Alta</td>
    </tr>
    <tr>
        <td>Risco</td>
        <td>Baixo</td>
    </tr>
    <tr>
        <td>Pre-condições / Suposições</td>
        <td>1. O secretário está com o sistema iniciado na tela principal. <br/> 2. A taxa de filiação já foi paga;</td>
    </tr>
    <tr>
        <td>Trigger</td>
        <td>O Aluno ou Professor solicita ao secretário filiação de Aluno na Federação;</td>
    </tr>
    <tr>
        <td>Fluxo de eventos</td>
        <td>1. O Aluno ou Professor solicita filiação de um aluno; <br/>
            2. O Secretário seleciona a opção “Cadastrar Aluno” do sistema; <br/>
            3. O Sistema exibe a tela de cadastro de alunos; <br/>
            4. O Aluno ou Professor fornece os dados do aluno a ser cadastrado; <br/>
            5. O Secretário insere os dados do Aluno no sistema; <br/>
            6. O Secretário seleciona a opção “Confirmar Cadastro”; <br/>
            7. O Sistema confirma a filiação do Aluno e fornece o número de filiado; </td>
    </tr>
        <tr>
        <td>Fluxo Alternativo</td>
        <td>6.a Dados inválidos foram fornecidos <br/> 
            6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos; <br/>
            6.a.2 Retorna para o passo 3. <br/>
            6.b Dados obrigatórios não foram fornecidos <br/>
            6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que os mesmos sejam fornecidos; <br/>
            6.b.2 Retorna para o passo 3.</td>
    </tr>
    <tr>
        <td>Pós-condições</td>
        <td>1. O Sistema emitir carteira de filiado</td>
    </tr>
    <tr>
        <td>Requisitos não-funcionais relacionados</td>
        <td>E1-1. Usabilidade <br/>
            E1-2. Confiabilidade </td>
    </tr>   
</table>

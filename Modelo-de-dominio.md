![Modelo de dominio](https://github.com/juvigato/Sistema-de-Judocas/blob/master/modelo%20de%20dominio.png)
<h4>Observações</h4>
<ol>
  <li>No Sistema haverá cadastro de alunos e profesores. As duas entidades possuem atributos em comum que foram colocados na classe Filiado.</li>
  <li>Foi preferido agregação ao invés de herança devido às associações das classes. Um aluno pode ser “promovido” a professor, e nesse caso ele deverá continuar com o mesmo número de filiado. No sistema deverá ser cadastrado um professor, relacionando-o a um filiado (aluno) já cadastrado no sistema. Um professor poderá se associar com várias entidades, enquanto um aluno só pode se associar com uma.</li>
</ol>

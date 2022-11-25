# Diagrama de Classe Refinado

![image](https://user-images.githubusercontent.com/13428676/201458217-c2247517-9471-467e-8acd-2cbcb816fe90.png)


***


# Modelo de Domínio

![image](https://user-images.githubusercontent.com/13428676/201458236-ef3489e6-20e9-4a39-808b-a950d204a0a2.png)

Observações:
> 1. No Sistema haverá cadastro de alunos e profesores. As duas entidades possuem atributos em comum que foram colocados na classe Filiado.
> 2. Foi preferido agregação ao invés de herança devido às associações das classes. Um aluno pode ser “promovido” a professor, e nesse caso ele deverá continuar com o mesmo número de filiado. No sistema deverá ser cadastrado um professor, relacionando-o a um filiado (aluno) já cadastrado no sistema. Um professor poderá se associar com várias entidades, enquanto um aluno só pode se associar com uma.


***


# Diagrama de Comunicação (Colaboração)

![image](https://user-images.githubusercontent.com/13428676/201458286-75566187-1a34-48bc-9d52-7ce6e08152af.png)

Observações:
> 1. Diagrama para o caso de uso “Cadastrar Aluno”.
> 2. Os outros casos de uso são semelhantes, mundando a apenas as classes


***


# Diagrama de Casos de Uso

![image](https://user-images.githubusercontent.com/13428676/203890487-51e3d780-7268-464d-95d6-6689b773b38f.png)


![image](https://user-images.githubusercontent.com/13428676/201458312-0e133ff1-43ec-4747-9f11-6ca1a0531145.png)

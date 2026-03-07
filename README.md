# Avaliação Prática: Sistema de Organização de Transporte 🚌

**Disciplina:** Lógica de Programação / Programação Orientada a Objetos  
**Curso:** Análise e Desenvolvimento de Sistemas (ADS) - IFCE Campus Umirim  
**Professor:** Luis Rodolfo  

---

##  Contexto do Desafio

O campus do IFCE em Umirim recebe diariamente estudantes de diversas cidades e rotas da região. A coordenação de infraestrutura precisa de um sistema básico para ajudar a organizar a alocação de vagas nos ônibus escolares, cruzando as informações dos alunos com os turnos de aula e a disponibilidade de cada rota.

Seu objetivo é desenvolver um script em **Python** que simule esse sistema de alocação, utilizando obrigatoriamente os conceitos de **funções, passagem de parâmetros, estruturas condicionais e retornos (`return`)**.

##  Requisitos do Sistema

O seu programa deve conter, no mínimo, as seguintes funcionalidades:

1. **Cadastro de Rotas e Vagas:** O sistema deve ter uma forma de armazenar rotas (ex: Rota 1 - Centro, Rota 2 - Interior) e a quantidade limite de vagas para cada uma.
2. **Função de Validação de Turno:** Uma função que receba o horário da aula do aluno e retorne qual o turno (Manhã, Tarde ou Noite).
3. **Função de Alocação (`alocar_aluno`):** Uma função central que receba como parâmetros: o nome do aluno, a rota desejada e o turno. 
    * A função deve verificar se ainda há vagas na rota solicitada.
    * Se houver vaga, o sistema confirma a alocação e diminui uma vaga do total.
    * Se não houver, o sistema retorna uma mensagem de "Lista de Espera".
4. **Execução Interativa:** O código final deve ter um menu simples (usando `input()`) para que o usuário final (o servidor do IFCE) possa tentar cadastrar pelo menos 3 alunos para demonstrar o código funcionando.

##  Regras de Avaliação (Atenção!)

Para que a prova seja validada, a entrega deve seguir **rigorosamente** os critérios abaixo:

* **Histórico de Desenvolvimento (Git):** O projeto deve ser construído de forma incremental. **Não serão aceitos repositórios com um único commit do tipo "projeto finalizado"**. Quero ver a evolução lógica do seu trabalho através dos commits (ex: `feat: cria funcao de validacao de turno`, `fix: corrige erro no desconto de vagas`).
* **Código Limpo e Comentado:** Seu código deve ser legível e conter comentários explicando as partes mais complexas da sua lógica.
* **A Defesa (Vídeo):** Você deve gravar um vídeo curto (3 a 5 minutos) compartilhando sua tela. No vídeo, você deve:
    1. Executar o código e mostrar ele funcionando.
    2. Explicar a lógica construída dentro da função principal de alocação.
    3. Explicar por que escolheu determinadas estruturas (como `if/elif` ou listas/dicionários).

##  Como Entregar

1. Faça o **Push** de todo o seu código para este repositório.
2. Cole o **Link deste seu repositório GitHub** no local indicado na nossa plataforma de aulas.
3. Cole o **Link do seu vídeo de defesa** (pode ser YouTube não listado, Google Drive com permissão de leitura, Loom, etc.) junto com a entrega do repositório.

Boa sorte e bom código!****

# Essa lista vai guardar todos os alunos cadastrados.
# Cada aluno vai ser um dicionário dentro dessa lista.
alunos = []


# Essa função recebe a nota do aluno e decide se ele foi
# Aprovado, ficou em Recuperação ou foi Reprovado.
def classificar_aluno(nota):
    if nota >= 7:       # Nota 7 ou mais = Aprovado
        return "Aprovado"
    elif nota >= 5:     # Nota entre 5 e 6.9 = Recuperação
        return "Recuperação"
    else:               # Nota abaixo de 5 = Reprovado
        return "Reprovado"


# Essa função soma todas as notas da turma e divide pelo
# número de alunos para calcular a média.
def calcular_media(lista_alunos):
    total = 0
    for aluno in lista_alunos:
        total = total + aluno["nota"]       # Vai somando nota por nota
    media = total / len(lista_alunos)       # len() conta quantos alunos tem na lista
    return media


# Essa função verifica se o nome digitado é válido.
# Um nome válido só tem letras — nenhum número pode aparecer.
# Se o nome for válido, ela retorna o nome limpo.
# Se for inválido, ela retorna None, que é o jeito do Python dizer "não tem nada aqui".
def validar_nome(entrada):
    nome_tratado = entrada.strip()                    # strip() apaga espaços que o usuário digitou antes ou depois do nome
    nome_sem_espacos = nome_tratado.replace(" ", "")  # replace() tira os espaços do meio para conseguir analisar só as letras

    if len(nome_tratado) == 0:      # Se após o strip não sobrou nada, o usuário não digitou nada de útil
        return None

    numeros = "0123456789"          # Essa string serve de referência — vamos comparar cada letra do nome com esses caracteres

    for caractere in nome_sem_espacos:      # Passa por cada letra do nome, uma por uma
        if caractere in numeros:            # "in" verifica se essa letra existe dentro da string de números
            return None                     # Achou um número no nome — retorna None para sinalizar que é inválido

    return nome_tratado     # Se chegou até aqui, o nome passou em tudo — retorna ele limpo


# Essa função verifica se a idade digitada é válida.
# Ela precisa ser um número inteiro e maior que zero.
# Retorna a idade como número inteiro, ou None se for inválida.
def validar_idade(entrada):
    idade_limpa = entrada.strip()       # strip() remove espaços acidentais que o usuário possa ter digitado

    if len(idade_limpa) == 0:           # Nada foi digitado
        return None

    try:
        idade = int(idade_limpa)        # int() tenta transformar o que foi digitado em número inteiro
    except ValueError:                  # Se o usuário digitou letras (ex: "abc"), o int() falha e cai aqui
        return None

    if idade <= 0:                      # Idade zero ou negativa não faz sentido
        return None

    return idade


# Essa função verifica se a nota digitada é válida.
# Ela precisa ser um número (pode ter vírgula/ponto) entre 0 e 10.
# Retorna a nota como número decimal, ou None se for inválida.
def validar_nota(entrada):
    nota_limpa = entrada.strip()        # strip() remove espaços acidentais

    if len(nota_limpa) == 0:            # Nada foi digitado
        return None

    try:
        nota_limpa = nota_limpa.replace(",", ".")   # replace() troca vírgula por ponto — assim "6,5" vira "6.5" antes de converter
        nota = float(nota_limpa)        # float() tenta transformar o que foi digitado em número decimal
    except ValueError:                  # Se o usuário digitou letras, o float() falha e cai aqui
        return None

    if nota < 0 or nota > 10:           # Nota fora do intervalo permitido
        return None

    return nota


# =============================================================
# Aqui começa o cadastro de fato.
# O programa vai ficar pedindo dados até o usuário dizer que
# não quer cadastrar mais nenhum aluno.
# =============================================================

continuar = "s"     # Começamos com "s" para entrar no loop logo de cara

while continuar == "s":

    # Fica pedindo o nome até o usuário digitar um nome válido (só letras)
    while True:
        entrada_nome = input("Digite o nome do aluno: ")
        nome = validar_nome(entrada_nome)

        if nome is None:    # None significa que a função rejeitou o nome
            print(f"Nome invalido: '{entrada_nome.strip()}'. Digite apenas letras, sem numeros.\n")
        else:
            break           # Nome aceito — sai desse loop e continua o cadastro

    # Fica pedindo a idade até o usuário digitar um número inteiro válido
    while True:
        entrada_idade = input("Digite a idade: ")
        idade = validar_idade(entrada_idade)

        if idade is None:   # None significa que a função rejeitou a idade
            print(f"Idade invalida: '{entrada_idade.strip()}'. Digite apenas numeros inteiros maiores que 0.\n")
        else:
            break           # Idade aceita — sai desse loop

    # Fica pedindo a nota até o usuário digitar um número entre 0 e 10
    while True:
        entrada_nota = input("Digite a nota (0 a 10): ")
        nota = validar_nota(entrada_nota)

        if nota is None:    # None significa que a função rejeitou a nota
            print(f"Nota invalida: '{entrada_nota.strip()}'. Digite um numero entre 0 e 10.\n")
        else:
            break           # Nota aceita — sai desse loop

    # Com nome, idade e nota validados, agora classificamos o aluno
    situacao = classificar_aluno(nota)

    # dict() cria um dicionário — pense nele como uma ficha do aluno,
    # onde cada informação tem um nome (chave) e um valor.
    aluno = dict(
        nome=nome,
        idade=idade,
        nota=nota,
        situacao=situacao
    )

    # Adiciona a ficha do aluno dentro da lista de alunos
    alunos.append(aluno)

    print(f"\nAluno '{nome}' cadastrado com sucesso!\n")

    # Pergunta se quer cadastrar mais alguém.
    # Só aceita "s" ou "n" — qualquer outra coisa pede de novo.
    while True:
        resposta = input("Deseja cadastrar outro aluno? (s/n): ")
        resposta_lower = resposta.strip().lower()   # strip() tira espaços, lower() converte para minúsculas (aceita S ou s)

        if resposta_lower in ["s", "n"]:    # "in" verifica se a resposta está entre as opções aceitas
            continuar = resposta_lower      # Atualiza o controle do loop principal
            break
        else:
            print("Digite apenas 's' para sim ou 'n' para nao.\n")

    print()



# Todos os alunos foram cadastrados.
# Agora vamos montar e exibir o resumo completo da turma.



print(" RESULTADO ")


aprovados   = 0
recuperacao = 0
reprovados  = 0

# Essa lista vai guardar informações extras dos alunos em recuperação
pontos_faltando = list()     # list() cria uma lista vazia — é o mesmo que escrever []

for aluno in alunos:
    # upper() coloca o nome em letras maiúsculas só na exibição — o nome original não muda
    linha = (
        f"Aluno: {aluno["nome"].upper()} | "
        f"Idade: {aluno["idade"]} | "
        f"Nota: {aluno["nota"]} | "
        f"Situacao: {aluno["situacao"]}"
    )
    print(linha)

    if aluno["situacao"] == "Aprovado":
        aprovados = aprovados + 1

    elif aluno["situacao"] == "Recuperação":
        recuperacao = recuperacao + 1

        # Calcula quantos pontos faltam para esse aluno chegar na nota 7 (mínimo para aprovação)
        pontos_faltando = 7.0 - aluno["nota"]

        # Guarda o nome e os pontos faltantes desse aluno num dicionário
        info_recuperacao = dict(
            nome=aluno["nome"],
            faltam=round(pontos_faltando, 2)  # round() arredonda para não aparecer casas decimais desnecessárias
        )
        pontos_faltando.append (info_recuperacao)    # Adiciona esse dicionário na lista de recuperação
 
    else:
        reprovados = reprovados + 1



media = calcular_media(alunos)
print(f"\nMedia da turma: {round(media, 2)}")
print(f"Aprovados:   {aprovados}")
print(f"Recuperacao: {recuperacao}")
print(f"Reprovados:  {reprovados}")

# Só mostra essa seção se tiver pelo menos um aluno em recuperação
if len(pontos_faltando) > 0:
    print("\n Pontos faltando para sair da Recuperacao ")

    for item in pontos_faltando:
        # join() cola todas as partes da lista em uma frase só, separando com espaço
        # Precisamos usar str() no número porque join() só trabalha com texto
        partes = [
            item["nome"],
            "precisa de mais",
            str(item["faltam"]),
            "ponto(s) para ser Aprovado"
        ]
        mensagem = " ".join(partes)
        print(f"  {mensagem}")

print("\n Destaques da turma ")

# Começa comparando com o primeiro aluno da lista como ponto de partida
maior_nota_aluno = alunos[0]
menor_nota_aluno = alunos[0]

for aluno in alunos:
    if aluno["nota"] > maior_nota_aluno["nota"]:    # Encontrou alguém com nota maior? Atualiza
        maior_nota_aluno = aluno

    if aluno["nota"] < menor_nota_aluno["nota"]:    # Encontrou alguém com nota menor? Atualiza
        menor_nota_aluno = aluno

print(f"Aluno com maior nota: {maior_nota_aluno['nome']} - {maior_nota_aluno['nota']}")
print(f"Aluno com menor nota: {menor_nota_aluno['nome']} - {menor_nota_aluno['nota']}")

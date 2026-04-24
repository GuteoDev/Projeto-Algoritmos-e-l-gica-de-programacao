# Projeto-Algoritmos-e-l-gica-de-programacao

""" Desenvolver um sistema em console utilizando a linguagem Python, 
capaz de gerenciar dados relacionados à Copa do Mundo FIFA 2026, 
aplicando as quatro operações fundamentais de persistência de dados:
    
    
    Create (Criar): cadastro de novos registros
    Read (Ler): listagem e busca de registros
    Update (Atualizar): edição de registros existentes
    Delete (Excluir): remoção de registros com confirmação """
    
    # Desenvolvendo do menu interativo
    
print ('====== Artilharia da copa do mundo de 2026 ======\n')

# Entidade Selecionada : Jogadores !

""" Dados solicitados Nome, Posição, Número de gols, Seleção """

# Iniciando com uma lista vazia , para armazenamento de dados dos jogadores.

jogadores = []

# Laço de reptição para iniciar um menu interativo. 
while True:
    
    print ('1) Adicionar jogador.')
    print ('2) Buscar jogador.')
    print ('3) Atualizar número de gols.')
    print ('4) Remover jogador.')
    print ('0) Sair.')
    opcao = input('Escolha uma opção [0 - 4] : ')
    
    if opcao == '0':
        break

# Condições correspondentes a opção escolhida pelo usuário. 

    elif opcao == '1' :
        # Nome e sobrenome são solicitados , para diminuir a probabilidade de nomes iguais.
        nome_jogador = input('Digite o nome e sobrenome do jogador : ').lower ()
        posicao = input('Posição do jogador: ').lower ()
        gols = input('Número de gols marcos no campeonato: ').lower ()
       
        # Caso tenha algum nome igual :
        
        if nome_jogador in jogadores:
            print (f'O jogador {nome_jogador} ja está cadastrado ')
        
        # Se não estiver repetinod o nome e sobrenome do jogador, este irá ser adicionado a lista de jogadores. 
        else:
            jogadores.append (nome_jogador)
            print ('Jogador adicionado a lista de artilharia.\n ')
    
    
    # Opção 2.
    
    """ Buscar o jogador na lista de artilharia. """
    
    if opcao == '2' :
        
        print ('====== Buscar jogador ======')
        
        buscar_jogador = input('Qual jogador deseja encontrar : '). lower ()
        
""" Após o usuário informar o nome do jogador, irei mostrar os dados deste
na tela , caso ele ja tenha salvo o nome deste jogador, caso contrário, será emitido
uma mensagem informando que o jogador não foi encontrado. """

# Lista de dicionário que guarda os dados dos jogadores.

buscar_jogador = {
    'nome' : '' ,
    'posicao' : '',
    'gols' : '',
    'selecao' : ''   
}
        # Caso o jogador esteja na lista, imprimir seus dados.
        
for jogador in buscar_jogador:
    
    if jogador ['nome'] == buscar_jogador:
        print : (f'{nome_jogador}')
        break
    else:
        print ('Jogador não encontrado. ')
        

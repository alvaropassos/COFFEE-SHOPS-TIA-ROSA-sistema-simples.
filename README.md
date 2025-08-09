# Coffee Shops Tia Rosa - Sistema simples

    produtos = []
    clientes = []
    pedidos = []

    while True:
    print("\n=== Coffee Shops Tia Rosa ===")
    print("1 - Cadastrar produto")
    print("2 - Listar produtos")
    print("3 - Cadastrar cliente")
    print("4 - Listar clientes")
    print("5 - Fazer pedido")
    print("6 - Listar pedidos")
    print("0 - Sair")
    opcao = input("Escolha: ")

    if opcao == "1":
        nome = input("Nome do produto: ")
        preco = float(input("Preço: "))
        produtos.append({"nome": nome, "preco": preco})
        print("Produto cadastrado!")

    elif opcao == "2":
        print("--- Produtos ---")
        for p in produtos:
            print(f"{p['nome']} - R$ {p['preco']:.2f}")

    elif opcao == "3":
        nome = input("Nome do cliente: ")
        telefone = input("Telefone: ")
        clientes.append({"nome": nome, "telefone": telefone})
        print("Cliente cadastrado!")

    elif opcao == "4":
        print("--- Clientes ---")
        for c in clientes:
            print(f"{c['nome']} - {c['telefone']}")

    elif opcao == "5":
        if not clientes or not produtos:
            print("Cadastre pelo menos 1 cliente e 1 produto antes de fazer pedidos.")
            continue
        nome_cliente = input("Nome do cliente: ")
        nome_produto = input("Nome do produto: ")
        qtd = int(input("Quantidade: "))
        pedidos.append({"cliente": nome_cliente, "produto": nome_produto, "quantidade": qtd})
        print("Pedido registrado!")

    elif opcao == "6":
        print("--- Pedidos ---")
        for p in pedidos:
            print(f"Cliente: {p['cliente']}, Produto: {p['produto']}, Qtd: {p['quantidade']}")

    elif opcao == "0":
        print("Saindo...")
        break

    else:
        print("Opção inválida!")

# piratas-moedas
codigo:
moedas = int(input("Digite o total de moedas: "))
piratas = int(input("Digite o total de piratas: "))
navios = int(input("Digite o número de navios: "))

cada_pirata = moedas / (piratas + 2 * navios)
cada_capitao = cada_pirata * 2

print(f"Cada capitão receberá {cada_capitao:.2f} moedas.")

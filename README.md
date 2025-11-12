# Programa-Preco-Final
Programa que recebe o preço original de um produto e um percentual de desconto, realizando o cálculo do preço final após a aplicação do desconto.
# Programa para calcular o preço final de um produto com desconto

# Solicita os dados ao usuário
preco_original = float(input("Informe o preço do produto: "))
percentual_desconto = float(input("Informe o percentual de desconto: "))

# Calcula o valor do desconto
valor_desconto = preco_original * (percentual_desconto / 100)

# Calcula o preço final
preco_final = preco_original - valor_desconto

# Exibe o resultado com duas casas decimais
print(f"O preço final do produto com desconto é: R$ {preco_final:.2f}")

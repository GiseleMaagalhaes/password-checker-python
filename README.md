import re

def verificar_senha(senha):
pontos = 0

if len(senha) >= 8:
pontos += 1
if re.search("[a-z]", senha):
pontos += 1
if re.search("[A-Z]", senha):
pontos += 1
if re.search("[0-9]", senha):
pontos += 1
if re.search("[@#$%^&+=!]", senha):
pontos += 1

if pontos <= 2:
return "Senha fraca ❌"
elif pontos == 3 or pontos == 4:
return "Senha média ⚠️"
else:
return "Senha forte ✅"


senha = input("Digite uma senha: ")
resultado = verificar_senha(senha)

print(f"Resultado: {resultado}")



# 🔐 Password Checker em Python

Projeto simples de verificação de força de senha, desenvolvido em Python.

## 📌 Objetivo
Analisar a segurança de uma senha com base em critérios como:
- Tamanho mínimo
- Letras maiúsculas e minúsculas
- Números
- Caracteres especiais

## 🚀 Tecnologias
- Python

## ▶️ Como executar
1. Instale o Python
2. Execute o arquivo:


## 💡 Exemplo
Digite uma senha e o sistema retorna:
- Senha fraca ❌
- Senha média ⚠️
- Senha forte ✅

## 📚 Aprendizados
- Uso de expressões regulares (regex)
- Validação de dados
- Boas práticas de segurança

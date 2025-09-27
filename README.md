# 🚀 Desafio AWS - EC2  
Este repositório contém minhas anotações, insights e o passo a passo que segui para realizar o desafio de criação e configuração de uma instância *Amazon EC2*.  

---

## 📌 Passo 1: Criação da instância  
- Tipo utilizado: *t2.micro (Free Tier)*  
- Sistema operacional: *Amazon Linux 2*  
- Configuração de *chave SSH* para acesso seguro  

---

## 📌 Passo 2: Configuração de segurança  
- Criação de *Security Group* com regras de entrada (SSH, HTTP, HTTPS)  
- Aplicação de *boas práticas de segurança*  

---

## 📌 Passo 3: Conexão e testes  
- Conexão via terminal com:  
  ```bash
   ssh -i chave.pem ec2-user@ip-da-instancia

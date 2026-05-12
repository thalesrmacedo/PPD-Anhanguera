# AULA PRÁTICA – MONGO DB  
  
**Passo 1 – Login na plataforma**  
  
•	Google: Mongo DB Atlas  
•	Sign in  
•	Login com Google  
•	Na página “Project Overview”, clicar em +Create  
•	Free – Create Deployment  
•	Drivers  
•	Trocar o Driver de JSON para Python  
•	Copiar o link e deixar guardado num bloco de notas  
•	Vá em “Security”, no último menu lateral esquerdo.  
•	Clique em “Database e Network Access”  
•	“Add New Database User”  
•	Authentication Method: Password  
•	Username: usuario  
•	Password: senha123  
•	Database User Privileges: Add Built In Role / Read and write to any database  
•	Clique em “Add User”  
•	Modificar a URI nos campos mongodb+srv://admin:<db_password>@cluster0 para: mongodb+srv://usuario:senha123@cluster0  
•	Liberar o IP em: Security → Network Access → IP Access List → Add IP Adress → Add Current IP Address. Aguardar  
•	Voltar para “Project Overview”, clique em Add Data  
•	Load Sample Data (manter o nome sugerido). Aguardar  
•	Abrir o Sample MFlix e analisar a estrutura  
  
**Parte 2 – Código no Visual Studio Code**  
  
•	Código base: https://www.youtube.com/watch?v=neQ1RF-3B4U  
•	Acessar o Git Hub do vídeo, clicar em Code e fazer o download  
•	python -m venv venv  
•	.\venv\Scripts\activate  
•	pip install -r requirements.txt  
•	Trocar a URI em mongopass.py  
•	python app.py  
•	Acessar: http://127.0.0.1:5000/livros , estará em branco (não existe esse banco de dados no MongoDB)  
•	Clicar, dentro do VSCode, livros,json. Copiar o texto  
•	Voltar ao Mongo DB, menu “Database” → Data Explorer  
•	Create Database  
•	Database Name: crud  
•	Collection Name: minhacolecao  
•	Abrir a pasta e adicionar os livros do json (Add Data)  
•	Voltar ao VSCode, mandar novamente o comando python app.py  
•	Acessar: http://127.0.0.1:5000/livros . Aparecerá preenchido  
•	Colocar o seguinte ID no documento e atualizar a página  
  
  {  
    "_id": 4,  
    "autor": "Machado de Assis",  
    "titulo": "Dom Casmurro"  
  }  
  
**Parte 3 – Operadores MATCH, LIMIT e LOOKUP**  
  
Escrever no ATLAS os comandos:  
  
•	{ autor: "Machado de Assis" }  
•	O operador $match é utilizado para filtrar documentos com base em critérios específicos, permitindo que você selecione apenas os documentos que atendem às condições definidas.  
  
•	{ _/id: { $gt: 2 } }  
•	O operador $limit é utilizado para restringir o número de documentos retornados na consulta, tornando as buscas mais rápidas e eficientes.  
  
•	O operador $lookup é usado para realizar junções entre coleções, semelhante ao conceito de JOIN em bancos relacionais. Ele permite combinar documentos de diferentes coleções com base em um campo comum (Precisaria de outra coleção, não faremos esse exemplo)
  
**EM CASO DE ERRO NO GITHUB DEV**  
  
Escrever no terminal os passos adicionais:  
  
pip install --upgrade pymongo  
pip install "pymongo[srv]"  
  
sudo apt update  
sudo apt install ca-certificates -y  
  
sudo update-ca-certificates  
  
No MongoDB Atlas:  
Security → Network Access  
Adicione o IP: 0.0.0.0/0
